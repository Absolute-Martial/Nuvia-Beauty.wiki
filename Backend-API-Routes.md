
Current API route documentation for `backend-engine` in the Nuvia Beauty `development` branch.

## Scope of this file

This file documents Route-Inventory visible in the application-level route file:

```text
backend-engine/Route-Inventory/api.php
```

Route-Inventory registered by installed packages, service providers, or the local `marvel/shop` package may exist outside this file. Document package-provided Route-Inventory separately when they are audited.

## Current app-level API Route-Inventory

### Authenticated user route

```http
GET /api/user
```

Current definition:

```php
Route::middleware('auth:api')->get('/user', function (Request $request) {
    return $request->user();
});
```

Current behavior:

| Field | Value |
|---|---|
| Route file | `Route-Inventory/api.php` |
| Middleware | `auth:api` |
| Response | Authenticated user object from `$request->user()` |
| Public route | No |

## Current route file imports

Current route file imports:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
```

## Current API route limitations

Current app-level `Route-Inventory/api.php` is minimal. It does not yet define:

```text
/api/v1 Route-Inventory
Storage-System-Architecture upload-slot Route-Inventory
beauty media Route-Inventory
provider orchestration Route-Inventory
health Route-Inventory
quota Route-Inventory
admin operational Route-Inventory
```

These may be added later, but they are not currently implemented in the app-level route file.

## Planned route convention

New backend-owned Route-Inventory should use versioned API prefixes.

Recommended pattern:

```text
/api/v1/{domain}/{resource}
```

Examples for future implementation:

```text
/api/v1/Storage-System-Architecture/upload-slots
/api/v1/Storage-System-Architecture/media/{mediaId}/confirm
/api/v1/Storage-System-Architecture/media/{mediaId}/download-url
/api/v1/beauty/sessions
/api/v1/beauty/analysis/tasks/{taskId}/status
/api/v1/beauty/profiles/{profileId}
/api/v1/beauty/recommendations
/api/v1/admin/Storage-System-Architecture/health
```

Do not document planned route examples as current implemented Route-Inventory.

## Route ownership rule

Route files should stay organized by domain as the backend grows.

Preferred future direction:

```text
Route-Inventory/api.php                      # high-level includes or minimal core Route-Inventory
Route-Inventory/api/v1/Storage-System-Architecture.php           # Storage-System-Architecture/media Route-Inventory
Route-Inventory/api/v1/beauty.php            # beauty domain Route-Inventory
Route-Inventory/api/v1/admin.php             # admin operations Route-Inventory
```

Alternative Laravel grouping inside `Route-Inventory/api.php` is acceptable for small scopes, but domain route files are preferred once route count grows.

## Middleware rules

Protected Route-Inventory must use existing authentication middleware. Do not trust frontend-provided user IDs, owner IDs, shop IDs, or role names.

Recommended access pattern:

```text
Auth middleware -> policy/gate/service authorization -> domain service action
```

Avoid:

```text
Request body owner_id -> direct database/Storage-System-Architecture action
```

## Response conventions

Recommended response envelope for new domain endpoints:

```json
{
  "data": {},
  "meta": {},
  "message": "Optional human-readable message"
}
```

Recommended error response shape:

```json
{
  "message": "Validation failed.",
  "errors": {
    "field": ["Reason"]
  }
}
```

Use Laravel defaults where appropriate, but keep new APIs predictable for frontend clients.

## Storage-System-Architecture route plan

Not implemented yet.

Planned Route-Inventory:

```http
POST /api/v1/Storage-System-Architecture/upload-slots
POST /api/v1/Storage-System-Architecture/media/{mediaId}/confirm
GET  /api/v1/Storage-System-Architecture/media/{mediaId}/download-url
DELETE /api/v1/Storage-System-Architecture/media/{mediaId}
```

Planned responsibilities:

| Route | Responsibility |
|---|---|
| `POST /upload-slots` | Validate actor/file intent and return short-lived presigned upload URL. |
| `POST /media/{mediaId}/confirm` | Verify uploaded object exists and mark media confirmed. |
| `GET /media/{mediaId}/download-url` | Authorize private read and return short-lived signed URL. |
| `DELETE /media/{mediaId}` | Mark media discarded and queue deletion. |

## Provider route plan

Not implemented yet.

Future provider Route-Inventory should not expose provider credentials or raw provider payloads.

Correct flow:

```text
Frontend request -> backend domain endpoint -> backend job/service -> provider API -> normalized backend response
```

## Documentation update rule

When a route is added, changed, moved, deprecated, or removed, update this file in the same commit.

Required route documentation fields:

```text
HTTP method
Path
Middleware
Request shape
Response shape
Authorization rule
Owner service/domain
Current/planned/deprecated status
```
