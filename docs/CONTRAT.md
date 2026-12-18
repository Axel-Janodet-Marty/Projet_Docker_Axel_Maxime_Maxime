# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> Rempli **ensemble** en séquence 0 et validé dans l'issue #5 « Contrat d'interface v1 ».
> Toute modification ultérieure passe par une PR relue par les rôles concernés.
>
> Validé par : API ☑ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy posée sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), mode `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (filename passé par `secure_filename`, `fichier` si vide) |

Création par `infra/init/init-aws.sh`, idempotente (relançable sans erreur).

## Message SQS (JSON, publié par l'API)

Publié dans `jobs` **après** l'upload S3 et l'écriture de l'item `PENDING`.

```json
{
  "job_id": "3f2b8c1e-5d4a-4b7e-9c2f-1a2b3c4d5e6f",
  "bucket": "uploads",
  "key": "3f2b8c1e-5d4a-4b7e-9c2f-1a2b3c4d5e6f/hello.txt",
  "submitted_at": "2026-12-18T14:00:00.000000+00:00"
}
```

| Champ | Type | Remarque |
|---|---|---|
| `job_id` | string | UUID v4 généré par l'API |
| `bucket` | string | toujours `uploads` (valeur de `BUCKET_NAME`) |
| `key` | string | clé S3 de l'objet à traiter |
| `submitted_at` | string | date ISO 8601 UTC de l'upload (même valeur que dans l'item DynamoDB) ; le worker peut l'ignorer |

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API (repris par le worker) | nom du fichier envoyé |
| `submitted_at` | S | API | date ISO 8601 UTC |
| `processed_at` | S | worker | date ISO 8601 UTC, si `DONE` |
| `lines` | N | worker | nombre de lignes (`str.splitlines`), si `DONE` |
| `words` | N | worker | nombre de mots (`str.split`), si `DONE` |
| `bytes` | N | worker | taille en octets, si `DONE` |
| `sha256` | S | worker | empreinte hexadécimale du contenu, si `DONE` |
| `error` | S | worker | message d'erreur (contient « introuvable » si fichier absent), si `FAILED` |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (10 Mo max) | `202 {"job_id": "…"}` · `400 {"error": "…"}` si `file` absent · `413` si trop gros |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB · `404 {"error": "…"}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "<APP_VERSION>"}` · `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | — | `200`, format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item complet `status=DONE`, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent (`NoSuchKey`) | erreur définitive : item `status=FAILED` + `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible (JSON invalide…) | `change_message_visibility(VisibilityTimeout=0)` pour un nouvel essai, `jobs_failed_total` +1 ; après 3 réceptions, SQS l'envoie dans `jobs-dlq` |

Le worker ne plante jamais à cause d'un message. Sur `SIGTERM`, il finit le message en cours puis s'arrête proprement. Réception en long polling (`WaitTimeSeconds=10`, `MaxNumberOfMessages=5`).

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total` (Counter) · `http_requests_total{route, code}` (Counter) · `upload_bytes` (Histogram, 100 o à 10 Mo) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

Cibles Prometheus : `api:8000` et `worker:9100` en compose, `tasks.api` et `tasks.worker` en Swarm.

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `SECRETS_DIR` | `/run/secrets` |
| `APP_VERSION` (API) | `1.0.0` (image) / `dev` (hors image) |
| `METRICS_PORT` (worker) | `9100` |

**Secrets** : en Swarm, deux Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` par l'API, le worker et l'init (créés par `scripts/swarm-up.sh`). S'ils sont absents (mode compose), repli sur les variables `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (`test` / `test` pour Floci).
