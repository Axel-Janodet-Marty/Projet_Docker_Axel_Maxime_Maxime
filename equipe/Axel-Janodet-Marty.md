# Fiche individuelle — @Axel-Janodet-Marty

> Cette fiche compte dans votre note individuelle : soyez précis et honnête.

## Rôle(s)

Plateforme et CI & Ops (équipe de 3).

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #1 | chore(team): add Axel-Janodet-Marty as Plateforme, CI & Ops | Refs #3 |
| #6 | docs(docs): fill interface contract v1 | #5 |
| #11 | feat(infra): idempotent AWS init (+ réseaux, volumes, durcissement compose) | #7, #8 |
| #13 | feat(infra): swarm secrets, replicas and rolling update | #12 |
| #14 | feat(ops): prometheus jobs and grafana dashboard | #9 |
| #15 | ci(ci): add build and trivy scan jobs | #10 |
| #19 | docs(docs): explain front/back networks | #18 |
| #26 | ci(ci): add e2e and ghcr push jobs | #25 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #2 | Ligne API de EQUIPE.md, CODEOWNERS /api/, fiche présente, Refs #3 |
| #4 | Ligne Worker corrigée, CODEOWNERS /worker/, doublon de fiche supprimé |
| #17 | Noms des métriques conformes au contrat, compute_stats testé (binaire inclus), tests et ruff en local |
| #21 | Cas DONE / FAILED / retry → DLQ conformes au contrat, 6 tests worker verts ; question sur le cas où l'écriture FAILED échoue |
| #28 | Long polling conforme au contrat (10 s, 5 messages), pas de plantage si SQS coupe, arrêt SIGTERM < 15 s ; messages non traités à l'arrêt non perdus |

## Une difficulté rencontrée et comment je l'ai résolue

Au début, aucune de nos PR d'équipe ne pouvait être mergée, même approuvée. En regardant la protection de `main`, j'ai vu que j'avais mis le check `rerun` comme obligatoire au lieu de `hygiene`. Comme `rerun` ne tourne jamais sur une PR, GitHub attendait pour rien. J'ai corrigé la règle dans Settings → Branches et tout s'est débloqué.

J'ai aussi eu le job `lint` rouge sur ma PR #11 : yamllint refusait `compose.yml` à cause d'espaces invisibles sur les lignes vides (venus d'un copier-coller) et d'un retour à la ligne manquant à la fin. J'ai nettoyé avec `sed -i 's/[[:space:]]*$//'` et vérifié avec `yamllint` avant de repousser. Depuis, je lance ce nettoyage avant chaque commit.

Enfin, plusieurs fois j'ai laissé `Closes #<numéro>` tel quel dans la description d'une PR, et `hygiene` passait au rouge. J'ai appris à corriger avec `gh pr edit <n> --body "Closes #…"` sans recréer la PR.

## Ce que j'ai appris d'un autre rôle

En relisant les PR du worker (#21 et #28), j'ai compris la différence entre une erreur définitive et une erreur passagère. Si le fichier n'existe pas dans S3, ça ne sert à rien de réessayer : le job passe en `FAILED` et le message est supprimé. Si le message est illisible, on le remet dans la queue et après 3 essais il part dans la DLQ, grâce à la redrive policy que j'avais créée dans `init-aws.sh`. J'ai vu comment mon travail de Plateforme est directement utilisé par le code du worker.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
(collez la sortie de ./scripts/check.sh infra et ./scripts/check.sh ops)
```
