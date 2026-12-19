# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : Red Hot Chilli Dockers · **Dépôt** : https://github.com/Axel-Janodet-Marty/Projet_Docker_Axel_Maxime_Maxime · **Release** : `v1.0.0`

---

## 1. Rôle API — @…

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> …

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> …

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> …

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> …

## 2. Rôle Worker — @MaxlaMenacee

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> Le message n'est pas perdu : `receive_message` le rend seulement invisible pendant le *visibility timeout*
> (30 s par défaut sur `jobs`). Sans `delete_message`, il redevient visible et un worker le reprend : le fichier
> reste dans S3, rien n'est perdu. Il peut donc être traité **deux fois** (livraison *at-least-once*) : c'est
> sans danger ici car le traitement est **idempotent** (mêmes stats et même SHA-256, `update_item` réécrit le même item).

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> **Définitive** : réessayer ne changera rien. Ex. fichier absent de S3 (`NoSuchKey`) : `process()` lève
> `PermanentError`, `handle()` écrit `status=FAILED` + `error` (« fichier introuvable ») et supprime le message.
> **Passagère** (ou inconnue) : un nouvel essai peut réussir. Ex. Floci injoignable, timeout réseau, ou JSON illisible :
> `change_message_visibility(VisibilityTimeout=0)` le remet tout de suite en file ; après 3 réceptions
> (`maxReceiveCount=3`), SQS le déplace dans `jobs-dlq` pour examen, sans bloquer les autres dépôts.

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> Avec `WaitTimeSeconds=10`, SQS garde la requête ouverte jusqu'à 10 s et répond **dès** qu'un message arrive :
> latence quasi nulle, et beaucoup moins d'appels à vide qu'une boucle `receive_message` + `sleep(1)`
> (1 requête / 10 s au repos au lieu de 1 / s, moins de CPU et de requêtes facturées sur un vrai AWS).
> Ça borne aussi l'arrêt : sur SIGTERM, le worker sort au plus tard après 10 s (`docker compose stop worker` < 15 s).

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> Un message reçu par une replica devient **invisible** pour les autres pendant le visibility timeout : une seule
> replica le traite, puis le supprime. Les 2 replicas se partagent donc la file sans doublon (hors plantage, cf. Q1).
> Preuve avec `./scripts/load.sh 200 8` : chaque replica traite une partie des jobs, et la somme égale le nombre d'uploads :
> `sum by (instance) (increase(jobs_processed_total[5m]))` (2 lignes, une par replica)
> `sum(increase(jobs_processed_total[5m]))` ≈ `sum(increase(uploads_total[5m]))` (pas de double traitement).

## 3. Rôle Plateforme — @Axel-Janodet-Marty

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

Le worker n'a besoin de joindre que Floci (S3, SQS, DynamoDB), et personne n'a besoin de le joindre : c'est lui qui va chercher ses messages dans SQS. Il est donc seulement sur `back`. Si un service exposé sur `front` (API, Grafana) est compromis, l'attaquant ne peut pas atteindre le worker ni Floci directement. Il ne peut donc ni lire ou effacer les fichiers et résultats, ni injecter de faux messages dans la queue. On réduit la surface d'attaque (moindre exposition, défense en profondeur).

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

- **Named volumes** (`floci-data`, `prometheus-data`, `grafana-data`) pour les **données** produites par les services. Docker les gère, elles survivent à `docker compose down` (sauf `-v`), ne dépendent pas de l'arborescence de la machine et marchent aussi en Swarm.
- **Bind mounts en lecture seule** (`./infra/init`, `./observability/...`) pour les **fichiers de configuration versionnés** dans Git : une modification dans le dépôt est vue immédiatement par le conteneur, et `:ro` empêche le conteneur de les modifier. En Swarm, ils sont remplacés par des `configs`.

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

`docker compose` construit les images (`build:`) et les lance sur la même machine : l'image est déjà dans le cache local. `docker stack deploy` ignore `build:` et confie les tâches au Swarm, qui peut les placer sur **n'importe quel nœud** : chaque nœud doit pouvoir **télécharger** l'image. Il faut donc une registry commune, ici `localhost:5000` (`scripts/swarm-up.sh` y pousse les images).

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

Le secret est monté comme un fichier dans `/run/secrets/<nom>` (ici `/run/secrets/aws_access_key_id` et `/run/secrets/aws_secret_access_key`), sur un système de fichiers en mémoire (tmpfs), et seulement dans les services qui le déclarent. Une variable d'environnement, elle, est visible avec `docker inspect`, transmise aux processus enfants et souvent écrite dans les logs ou les rapports d'erreur. Le secret est chiffré dans le Swarm (Raft) et n'apparaît ni dans `docker inspect`, ni dans l'image, ni dans `stack.yml`.

Preuve, sur notre stack Swarm :

```
$ docker exec $(docker ps -qf name=pipeline_api | head -1) ls -l /run/secrets
total 8
-r--r--r-- 1 root root 4 Dec 19 10:36 aws_access_key_id
-r--r--r-- 1 root root 4 Dec 19 10:36 aws_secret_access_key
```

## 4. Rôle CI & Ops — @Axel-Janodet-Marty

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

Une fois poussée, l'image est publique et peut être tirée et déployée par n'importe qui (ou par notre propre Swarm). Scanner avant permet de **bloquer** la publication d'une image avec une faille CRITICAL : le job `push` dépend de `scan` (via `e2e`) et ne tourne pas si le scan échoue. Après coup, il serait trop tard : l'image vulnérable serait déjà distribuée.

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ?

Pour GitHub, un job **sauté** (`skipped`) compte comme **réussi** pour un check obligatoire. Or `e2e` est sauté si un job dont il dépend échoue, et sur les PR équipe/doc : exiger `e2e` laisserait passer une PR dont le lint a échoué. `ci-ok` tourne **toujours** (`if: always()`), lit le résultat de tous les jobs et échoue si l'un d'eux n'est pas `success` (seul `push`, volontairement sauté hors de `main`, est accepté en `skipped`). Un seul check obligatoire couvre ainsi tout le pipeline, même quand on ajoute des jobs.

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

En Swarm, le nom `api` résout vers l'**IP virtuelle** (VIP) du service, qui répartit chaque requête sur une replica différente : Prometheus verrait une seule cible et mélangerait les métriques des replicas. `tasks.api` résout vers l'**IP de chaque tâche** : avec `dns_sd_configs`, Prometheus découvre chaque replica et la scrape séparément (label `instance`), ce qui permet de voir comment les 2 replicas se partagent le travail.

**Q4.** Que voit-on dans Grafana pendant `./scripts/load.sh 200 8` ?

On a envoyé 200 fichiers (8 en même temps). Le panel « Jobs traites et echoues » monte à environ **3,5 jobs par seconde**, et la courbe des échecs reste à **0** : tous les fichiers ont été traités.

![Jobs traites et echoues](docs/captures/q4-jobs-traites.png)

Ensuite, dans Grafana Explore, la requête `sum by (instance) (rate(jobs_processed_total[1m]))` affiche une courbe par worker. On voit **2 courbes** (`10.0.1.32` et `10.0.1.35`), à environ 1,6 et 1,9 jobs/s. Ensemble, elles font bien les 3,5 jobs/s : les 2 workers se partagent le travail, et chaque fichier n'est traité qu'une seule fois.

![Debit par replica](docs/captures/q4-par-instance.png)

On peut voir chaque worker séparément parce qu'en Swarm Prometheus utilise `tasks.worker`, qui donne l'adresse de chaque replica. Les autres adresses dans la légende sont d'anciens conteneurs (avant notre correctif tmpfs) qui n'existent plus.

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> **Rolling update (1.0.0 → 1.1.0).** Dans un premier terminal, on appelle `/healthz` toutes les 0,5 s :
> `while true; do curl -s localhost:8000/healthz; echo; sleep 0.5; done`.
> Dans un deuxième terminal, on construit et pousse la version 1.1.0, puis on met à jour le service :
> `TAG=1.1.0 docker compose build api && TAG=1.1.0 docker compose push api`
> `docker service update --image localhost:5000/pipeline-api:1.1.0 pipeline_api`
> Au bout d'environ 1 minute, `/healthz` affiche `"version":"1.1.0"` au lieu de `"version":"1.0.0"`,
> et **aucune erreur** dans le premier terminal : pas de coupure. Swarm remplace les replicas une par une,
> et démarre la nouvelle avant d'arrêter l'ancienne (`order: start-first`), donc il y en a toujours une qui répond.
>
> **Rollback.** On pousse une image cassée exprès (`pipeline-api:broken`, qui s'arrête tout de suite avec `CMD ["false"]`),
> puis `docker service update --image localhost:5000/pipeline-api:broken pipeline_api`.
> La nouvelle replica ne marche jamais, donc Swarm annule tout seul la mise à jour (`failure_action: rollback`), en moins d'une minute :
>
> ```
> $ docker service inspect pipeline_api --format '{{.UpdateStatus.State}} {{.Spec.TaskTemplate.ContainerSpec.Image}}'
> rollback_completed localhost:5000/pipeline-api:1.1.0
> ```
>
> Les anciennes replicas en 1.1.0 n'ont jamais été arrêtées, donc là non plus **pas de coupure**.
>
> **Problème trouvé.** Au premier lancement en Swarm, l'API ne démarrait pas (0/2, erreur `No usable temporary directory found`).
> Swarm ignore l'option `tmpfs:`, donc `/tmp` était en lecture seule et l'API plantait. La CI ne l'avait pas vu
> car elle teste avec `docker compose`. On l'a corrigé dans `stack.yml` ([#41](https://github.com/Axel-Janodet-Marty/Projet_Docker_Axel_Maxime_Maxime/issues/41), [#42](https://github.com/Axel-Janodet-Marty/Projet_Docker_Axel_Maxime_Maxime/pull/42)).

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> On a ajouté le champ `submitted_at` (l'heure de l'upload) dans le message SQS. Il manquait dans le contrat,
> alors que l'API l'envoyait déjà et que le worker en avait besoin pour calculer le temps total de traitement.
> On s'est mis d'accord entre API, Worker et Plateforme, puis on a mis à jour `docs/CONTRAT.md` : [PR #39](https://github.com/Axel-Janodet-Marty/Projet_Docker_Axel_Maxime_Maxime/pull/39).

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> …

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> …

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …
