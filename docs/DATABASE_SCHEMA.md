# Database Schema — CampaignPilot AI (PostgreSQL 16)

Multi-tenant from day one: every business table carries `organization_id`.

## organizations
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| name | text | |
| created_at | timestamptz | |

## users
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| organization_id | UUID FK → organizations.id | |
| email | text unique | |
| hashed_password | text | nullable if OAuth-only |
| role | enum(owner, admin, editor, viewer) | |
| created_at | timestamptz | |

## social_accounts
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| organization_id | UUID FK | |
| platform | enum(instagram, facebook, linkedin, whatsapp) | |
| external_account_id | text | platform's own ID |
| access_token | text (encrypted at rest) | |
| refresh_token | text (encrypted, nullable) | |
| token_expires_at | timestamptz | |
| status | enum(connected, expired, revoked) | |

## campaigns
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| organization_id | UUID FK | |
| name | text | |
| brief | text | original human input |
| goal | enum(admissions, awareness, engagement, lead_gen) | |
| target_platforms | text[] | |
| status | enum(draft, generating, review, scheduled, active, completed, archived) | |
| created_by | UUID FK → users.id | |
| created_at | timestamptz | |

## content_pieces
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| campaign_id | UUID FK → campaigns.id | |
| platform | enum(instagram, facebook, linkedin, whatsapp) | |
| type | enum(caption, image, video, carousel) | |
| body_text | text | nullable |
| media_url | text | nullable, points to GCS |
| hashtags | text[] | |
| variant_label | text | e.g. "A", "B" for optimization testing |
| status | enum(pending_review, approved, rejected) | |
| generated_by_agent | text | agent name/version |
| created_at | timestamptz | |

## scheduled_posts
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| content_piece_id | UUID FK → content_pieces.id | |
| social_account_id | UUID FK → social_accounts.id | |
| scheduled_time | timestamptz | |
| status | enum(scheduled, publishing, published, failed, canceled) | |
| platform_post_id | text | nullable, set after publish |
| retry_count | int default 0 | |
| created_at | timestamptz | |

## analytics_metrics
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| scheduled_post_id | UUID FK → scheduled_posts.id | |
| impressions | bigint | |
| likes | bigint | |
| comments | bigint | |
| shares | bigint | |
| clicks | bigint | |
| engagement_rate | numeric | computed |
| fetched_at | timestamptz | |

## agent_runs
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| campaign_id | UUID FK, nullable | |
| agent_name | text | e.g. "content_agent" |
| input_payload | jsonb | |
| output_payload | jsonb | |
| model_used | text | e.g. "gemini-2.5-pro" |
| tokens_used | int | nullable |
| latency_ms | int | |
| status | enum(success, error) | |
| error_message | text | nullable |
| created_at | timestamptz | |

## Indexing Notes
- `content_pieces(campaign_id, platform)` — dashboard filters heavily by this.
- `scheduled_posts(scheduled_time, status)` — Celery beat's polling query.
- `agent_runs(campaign_id, created_at desc)` — audit trail retrieval.
- pgvector column deferred until content-similarity/embedding features are actually built (planned on `content_pieces.embedding`, `vector(768)`, once Optimization Agent needs semantic recall).

## ER Relationships (summary)
```
organizations 1───* users
organizations 1───* social_accounts
organizations 1───* campaigns
campaigns     1───* content_pieces
content_pieces 1───* scheduled_posts
social_accounts 1───* scheduled_posts
scheduled_posts 1───* analytics_metrics
campaigns     1───* agent_runs
```
