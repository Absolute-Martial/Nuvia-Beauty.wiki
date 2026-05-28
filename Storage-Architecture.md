
Root Storage-Architecture System-Architecture notes for Phase 4.

## Current implementation

Nuvia Beauty now uses a backend-owned S3-compatible Storage-Architecture contract implemented in Laravel.

Implemented surfaces:

- provider-neutral S3 environment variables in `backend-engine/.env.example`
- explicit public and private disks in `backend-engine/config/filesystems.php`
- Storage-Architecture metadata in `beauty_media_assets`
- signed upload and download APIs under `/api/v1/Storage-Architecture/*`

## Public and private separation

Current Storage-Architecture split:

| Disk | Visibility | Purpose |
|---|---|---|
| `s3_public` | public | product and other public assets |
| `s3_beauty_inputs` | private | uploaded customer/source beauty media |
| `s3_beauty_results` | private | generated recommendation or beauty result media |
| `s3_beauty_calibration` | private | calibration-only media |

Rules:

- browser uploads go through short-lived signed URLs
- browser downloads for private media go through short-lived signed URLs
- Storage-Architecture credentials stay backend-only
- media bytes are never stored in MySQL

## Current API contract

Implemented Route-Inventory:

```text
POST   /api/v1/Storage-Architecture/upload-slots
POST   /api/v1/Storage-Architecture/media/{mediaId}/confirm
GET    /api/v1/Storage-Architecture/media/{mediaId}/download-url
DELETE /api/v1/Storage-Architecture/media/{mediaId}
```

These APIs are owned by `backend-engine`. Frontend apps consume them through REST only.

## Provider strategy

Current contract:

```text
S3-compatible first
```

This allows:

- MinIO AIStor
- AWS S3
- other S3-compatible providers

without hardcoding provider-specific controller logic into the browser or frontend apps.

## Current follow-up items

Not implemented yet:

- scheduled expired-media cleanup registration
- Storage-Architecture operations dashboard UI in admin or vendor apps
