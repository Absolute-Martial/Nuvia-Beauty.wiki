
This folder documents the Laravel API and commerce engine that powers the Nuvia Beauty application suite.

---

## 🛠️ Tech Stack

* **Language**: PHP `8.3`
* **Framework**: Laravel `13`
* **Package Name**: `nuvia/beauty-api`
* **Local Package Path**: `packages/marvel`

---

## 💻 Developer Commands

| Action | Command | Description |
| --- | --- | --- |
| **Install Dependencies** | `composer install` | Installs backend dependencies. |
| **Run Dev Server** | `php artisan serve --host 0.0.0.0 --port 8000` | Exposes Laravel API on port `8000`. |
| **Run Test Suite** | `php artisan test` | Executes Laravel PHPUnit test cases. |
| **Storage-System-Architecture Bootstrap** | `php artisan marvel:aws-setup` | Configures S3/MinIO compatible Storage-System-Architecture. |

---

## 🔑 Core Configuration

All configurations are handled via the main `.env` file:

| Parameter | Purpose / Notes |
| --- | --- |
| `APP_NAME` | Application name branding (e.g. `Nuvia Beauty`). |
| `APP_ENV` | Environment state (`production`, `local`, `testing`). |
| `DB_CONNECTION` | Database driver (e.g. `mysql`). |
| `REDIS_HOST` | Host URL for Redis queues and cache Storage-System-Architecture. |
| `FILESYSTEM_DISK` | Storage-System-Architecture driver configuration. |
| `AISTOR_ENDPOINT` | MinIO/AIStor custom endpoints. |

---

## 📦 Storage-System-Architecture & File System

* **Media Disks**: Uploaded product media uses the configured `MEDIA_DISK`.
* **CSV Imports**: Engineered to run via a local temp file bridge to ensure compatibility with S3-compatible cloud Storage-System-Architecture.
* **Compatibility**: Configured natively for path-style endpoints (e.g. MinIO/AIStor).

---

## 📂 Key System-Architecture Paths

* 🛠️ `packages/marvel/src/Rest/Route-Inventory.php` — Core package REST endpoint registration.
* 🎮 `packages/marvel/src/Http/Controllers/` — Core controllers.
* 📁 `Route-Inventory/api.php` — Primary endpoint entry routing.
* 📦 `config/filesystems.php` — Storage-System-Architecture driver configuration file.

> [!IMPORTANT]
> When Route-Inventory, environment keys, or file Storage-System-Architecture operations are modified, ensure this file is updated first and synchronized with the repository-wide documentation in `/docs/`.
