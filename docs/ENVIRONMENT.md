# Environment Variables — CampaignPilot AI

Never commit real values. `.env` files stay git-ignored; only `.env.example` (values blank/placeholder) is committed.

## Application
| Variable | Description |
|---|---|
| `ENVIRONMENT` | `development` \| `staging` \| `production` |
| `APP_SECRET_KEY` | Session/JWT signing base secret |
| `FRONTEND_URL` | Used for CORS + OAuth redirect construction |
| `AUTO_PUBLISH_ENABLED` | `false` in MVP; gates fully autonomous publishing |

## Database
| Variable | Description |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `REDIS_URL` | Redis connection string (cache + Celery broker) |

## Auth
| Variable | Description |
|---|---|
| `JWT_SECRET` | Access/refresh token signing key |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | e.g. `30` |
| `JWT_REFRESH_TOKEN_EXPIRE_DAYS` | e.g. `7` |
| `GOOGLE_OAUTH_CLIENT_ID` | For "Sign in with Google" |
| `GOOGLE_OAUTH_CLIENT_SECRET` | " |

## AI / Agents
| Variable | Description |
|---|---|
| `GOOGLE_GENAI_API_KEY` | Gemini API key (AI Studio) — or use `GOOGLE_APPLICATION_CREDENTIALS` if calling via Vertex AI |
| `GOOGLE_CLOUD_PROJECT` | GCP project ID (Vertex AI, Imagen, GCS) |
| `VERTEX_AI_LOCATION` | e.g. `us-central1` |
| `GEMINI_MODEL_NAME` | e.g. `gemini-2.5-pro` |
| `IMAGEN_MODEL_NAME` | e.g. `imagen-3.0` |

## Storage
| Variable | Description |
|---|---|
| `GCS_BUCKET_NAME` | Bucket for generated media assets |
| `GOOGLE_APPLICATION_CREDENTIALS` | Path to service account JSON (local dev only; use workload identity in Cloud Run) |

## Social Platform Integrations
| Variable | Description |
|---|---|
| `META_APP_ID` | Facebook/Instagram Graph API app ID |
| `META_APP_SECRET` | " |
| `META_WEBHOOK_VERIFY_TOKEN` | For webhook subscription verification |
| `LINKEDIN_CLIENT_ID` | LinkedIn Marketing API |
| `LINKEDIN_CLIENT_SECRET` | " |
| `WHATSAPP_BUSINESS_TOKEN` | WhatsApp Business Cloud API access token |
| `WHATSAPP_PHONE_NUMBER_ID` | " |

## Observability
| Variable | Description |
|---|---|
| `SENTRY_DSN` | Error tracking |
| `LOG_LEVEL` | `debug` \| `info` \| `warning` \| `error` |

## Celery
| Variable | Description |
|---|---|
| `CELERY_BROKER_URL` | Typically same as `REDIS_URL` |
| `CELERY_RESULT_BACKEND` | Typically same as `REDIS_URL` |

## Security note
`access_token`/`refresh_token` values stored in the `social_accounts` table (see [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)) must be encrypted at rest — encryption key is a separate secret (`SOCIAL_TOKEN_ENCRYPTION_KEY`), never the same as `APP_SECRET_KEY`, so key rotation for one doesn't force rotation of the other.
