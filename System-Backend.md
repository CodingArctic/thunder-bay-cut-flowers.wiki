# Backend API and Request Flow Documentation

## Overview
This system is an Express backend serving:
- JSON API endpoints under /api
- Static frontend assets from a prebuilt Next export
- Cookie-based authenticated sessions for user-facing API calls
- API key-based authentication for device image ingestion

Primary backend entry points:
- [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js)
- [bin/www](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/bin/www)
- [routes/auth.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/auth.js)
- [routes/login.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/login.js)
- [routes/register.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/register.js)
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js)
- [routes/monitors.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/monitors.js)
- [routes/user.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/user.js)

## Runtime Request Pipeline

| Step | Stage | Implementation |
|---|---|---|
| 1 | Server startup on PORT or 3000 | [bin/www](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/bin/www#L13), [bin/www](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/bin/www#L19) |
| 2 | Core middleware stack | [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L18), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L22) |
| 3 | Global auth gate for non-public requests | [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L25), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L48) |
| 4 | Router mounting for API domains | [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L52), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L58) |
| 5 | Static frontend hosting from client/out | [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L61) |
| 6 | API and non-API 404 handling | [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L66), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L68), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L70) |

Public-path bypass details:
- Public path allowlist: [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L26)
- Static asset bypass: [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L38)
- Next internal bypass: [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L41)

## Authentication Model

### User Session Auth
- JWT generation: [routes/auth.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/auth.js#L18)
- Cookie set on login: [routes/login.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/login.js#L50)
- Cookie validated and request user attached: [routes/auth.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/auth.js#L37)
- API unauthenticated behavior (401): [routes/auth.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/auth.js#L43)

### Device Auth
- API key read from x-device-api-key or x-api-key: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L42)
- API key monitor authorization: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L57)

## API Route Reference

### Auth and Account Entry
| Method | Path | Auth | Purpose | Key Responses |
|---|---|---|---|---|
| POST | /api/login | Public | Validate credentials, issue auth cookie | 200 success, 400 missing fields, 401 invalid credentials |
| POST | /api/login/logout | Public | Clear auth cookie | 200 success |
| POST | /api/register | Public | Create a new user account | 201 success, 400 validation errors, 409 conflicts |

Implementation:
- Login handler: [routes/login.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/login.js#L16)
- Logout handler: [routes/login.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/login.js#L70)
- Register handler: [routes/register.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/register.js#L11)

### Device Record Ingestion and Retrieval
| Method | Path | Auth | Purpose | Key Responses |
|---|---|---|---|---|
| POST | /api/record | Device API key | Upload image and ingest record for key-associated monitor | 200 accepted after durable file save, 400/401/403 errors |
| POST | /api/record/:monitorID | Device API key | Same as above, explicit monitor authorization check | 200 accepted, 400/401/403 |
| GET | /api/record/recent/:monitorID | User cookie | Recent records for a monitor, optional limit | 200 list, 400/403/404 |
| GET | /api/record/range/:monitorID | User cookie | Time-range records with raw/hour/auto aggregation | 200 payload with metadata and data |
| GET | /api/record/image/:recordID | User cookie | Return image file associated with a record | 200 file, 400/403/404 |

Implementation:
- Ingestion core: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L51)
- Upload endpoints: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L234), [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L238)
- Recent endpoint: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L253)
- Range endpoint: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L284)
- Image endpoint: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L362)

Ingestion behavior notes:
- JPEG enforcement: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L75)
- File moved to disk first: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L89)
- Immediate success response after save: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L95)
- Async background analysis starts after response: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L98)
- CV pipeline can be env-disabled with CV_ANALYSIS_ENABLED=false, which makes scoring Gemini-only (and falls back to prior/default score if Gemini fails): [scripts/analyze.py](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/scripts/analyze.py)
- Alert email integration: [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L161)

### Monitor Management
| Method | Path | Auth | Purpose | Key Responses |
|---|---|---|---|---|
| GET | /api/monitors/all | User cookie | List monitors associated with authenticated user | 200 list |
| POST | /api/monitors/claim | User cookie | Associate user to monitor via device API key | 200 success, 400/404/500 |
| POST | /api/monitors/create | User cookie | Create monitor + API key, then associate with user | 201 success, 400/500 |

Implementation:
- List monitors: [routes/monitors.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/monitors.js#L10)
- Claim monitor: [routes/monitors.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/monitors.js#L22)
- Create monitor: [routes/monitors.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/monitors.js#L51)
- API key generation: [routes/monitors.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/monitors.js#L6)

### User Profile and Preferences
| Method | Path | Auth | Purpose | Key Responses |
|---|---|---|---|---|
| GET | /api/user/me | User cookie | Return authenticated user profile and settings defaults | 200 user, 404/500 |
| GET | /api/user/alerts/recent | User cookie | Return recent alerts for user-linked monitors | 200 alerts |
| PATCH | /api/user/settings/notifications | User cookie | Update account-level notifications.enabled | 200 updated settings, 400/500 |

Implementation:
- Current user: [routes/user.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/user.js#L24)
- Recent alerts: [routes/user.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/user.js#L47)
- Notification patch: [routes/user.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/user.js#L63)

## Frontend to Backend Request Transport Flow
This section describes request transport only, not frontend component internals.

| Step | Behavior | Implementation |
|---|---|---|
| 1 | Build full API URL using NEXT_PUBLIC_API_BASE_URL | [client/app/utils/api-request.ts](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/client/app/utils/api-request.ts#L11) |
| 2 | Always include credentials so auth cookie is sent | [client/app/utils/api-request.ts](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/client/app/utils/api-request.ts#L22) |
| 3 | JSON body encoding for POST/PUT/PATCH, FormData passthrough | [client/app/utils/api-request.ts](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/client/app/utils/api-request.ts#L29) |
| 4 | Normalize non-OK responses into thrown HTTP errors | [client/app/utils/api-request.ts](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/client/app/utils/api-request.ts#L37) |
| 5 | Return parsed JSON, or null for empty response | [client/app/utils/api-request.ts](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/client/app/utils/api-request.ts#L57) |

## End-to-End Request Paths

### User Login and Protected API Access
| Step | Action |
|---|---|
| 1 | Client sends POST /api/login with username and password |
| 2 | Backend validates credentials and sets auth_token cookie |
| 3 | Subsequent client API calls include cookie automatically |
| 4 | Global auth middleware validates token and attaches user context |
| 5 | Protected endpoints return requested data or 401/403/404 |

References:
- [routes/login.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/login.js#L50)
- [routes/auth.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/auth.js#L37)
- [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L25)

### Device Upload and Async Analysis
| Step | Action |
|---|---|
| 1 | Device sends multipart image + API key to /api/record or /api/record/:monitorID |
| 2 | Backend validates API key and monitor authorization |
| 3 | Backend saves uploaded JPEG to disk |
| 4 | Backend responds 200 immediately after save |
| 5 | Background task runs analysis, persistence, and optional alert dispatch |

References:
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L51)
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L95)
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L98)

### Dashboard and History Data Retrieval
| Step | Action |
|---|---|
| 1 | Authenticated client requests recent or range endpoint |
| 2 | Backend validates monitor access against authenticated user |
| 3 | Backend returns raw series or hourly aggregation payload |

References:
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L253)
- [routes/record.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/routes/record.js#L284)

## Operational Notes
- Server port defaulting logic: [bin/www](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/bin/www#L13)
- Static export directory wiring: [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L16), [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L61)
- API 404 JSON behavior: [app.js](https://github.com/CodingArctic/thunder-bay-cut-flowers/tree/main/app.js#L68)