# API List (v1) — CampaignPilot AI

Base path: `/api/v1`. Auth: `Authorization: Bearer <JWT>` unless noted. All list endpoints are paginated (`?page=&page_size=`) and scoped to the caller's `organization_id`.

## Auth
| Method | Path | Description |
|---|---|---|
| POST | /auth/register | Create organization + owner user |
| POST | /auth/login | Email/password login → access+refresh JWT |
| POST | /auth/refresh | Exchange refresh token for new access token |
| POST | /auth/logout | Revoke refresh token |
| GET | /auth/me | Current user profile |

## Organizations & Users
| Method | Path | Description |
|---|---|---|
| GET | /organizations/me | Current org details |
| PATCH | /organizations/me | Update org settings |
| GET | /users | List users in org |
| POST | /users/invite | Invite a teammate |
| PATCH | /users/{id}/role | Change role |

## Social Accounts (Platform Connections)
| Method | Path | Description |
|---|---|---|
| GET | /social-accounts | List connected platform accounts |
| POST | /social-accounts/connect/{platform} | Start OAuth connect flow |
| GET | /social-accounts/callback/{platform} | OAuth callback handler |
| DELETE | /social-accounts/{id} | Disconnect account |

## Campaigns
| Method | Path | Description |
|---|---|---|
| GET | /campaigns | List campaigns |
| POST | /campaigns | Create campaign from brief (triggers Orchestrator Agent async) |
| GET | /campaigns/{id} | Campaign detail incl. status |
| PATCH | /campaigns/{id} | Update brief/goal/platforms |
| DELETE | /campaigns/{id} | Archive campaign |
| POST | /campaigns/{id}/regenerate | Re-run content generation |

## Content Pieces
| Method | Path | Description |
|---|---|---|
| GET | /campaigns/{id}/content | List generated content for a campaign |
| GET | /content/{id} | Content detail |
| PATCH | /content/{id} | Edit generated copy/media |
| POST | /content/{id}/approve | Approve for scheduling |
| POST | /content/{id}/reject | Reject, optionally with feedback for regeneration |

## Scheduling
| Method | Path | Description |
|---|---|---|
| GET | /schedule | Calendar view of scheduled posts (date range query) |
| POST | /content/{id}/schedule | Assign a scheduled time + account |
| PATCH | /scheduled-posts/{id} | Reschedule |
| DELETE | /scheduled-posts/{id} | Cancel a scheduled post |
| POST | /scheduled-posts/{id}/publish-now | Force immediate publish |

## Analytics
| Method | Path | Description |
|---|---|---|
| GET | /analytics/campaigns/{id} | Aggregated performance for a campaign |
| GET | /analytics/posts/{id} | Metrics for one post |
| GET | /analytics/overview | Org-wide dashboard summary |
| POST | /analytics/refresh/{scheduled_post_id} | Force-refresh metrics from platform |

## Agents (internal/observability)
| Method | Path | Description |
|---|---|---|
| GET | /agents/runs | List agent execution logs (audit trail) |
| GET | /agents/runs/{id} | Single agent run detail (input/output/tokens/latency) |
| GET | /agents/jobs/{job_id} | Poll async orchestrator job status |

## Webhooks (inbound, unauthenticated but signature-verified)
| Method | Path | Description |
|---|---|---|
| POST | /webhooks/meta | Meta platform events (comments, insights updates) |
| POST | /webhooks/linkedin | LinkedIn events |
| POST | /webhooks/whatsapp | WhatsApp Business events |

## Conventions
- All mutating endpoints return the updated resource.
- Errors follow `{ "error": { "code": "...", "message": "..." } }` with standard HTTP status codes.
- Long-running agent operations return `202 Accepted` + `job_id`, polled via `/agents/jobs/{job_id}`.
