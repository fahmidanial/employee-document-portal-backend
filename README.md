# Employee Document Portal (Backend)

This repository contains the **backend API** for the Employee Document Portal. It provides secure authentication, role-based access control, document management, dashboard statistics, and activity logging for company-wide document operations.

# Business Context

ABC Corporation has 200+ employees across 5 departments and currently faces:
1. Security risks from improper document access
2. Time wasted searching for documents
3. Version confusion from scattered files
4. No audit trail of document access

This backend centralizes document management with secure APIs, controlled access, and searchable metadata.

# 🚀 Backend (Laravel 12)

### 🛠️ Tech Stack
- **Framework:** Laravel 12
- **Authentication:** Laravel Sanctum
- **Database:** PostgreSQL
- **Data Seeding:** Faker-based seed data
- **Server:** Laravel Herd or `php artisan serve`

### 📦 Setup & Installation
1. `composer install`
2. `cp .env.example .env`
3. Configure database and app environment in `.env`
4. `php artisan key:generate`
5. `php artisan migrate --seed`
6. Start API server:
   ```bash
   php artisan serve
   ```

### 🛣️ API Endpoints

#### Authentication
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/register` | Register new user |
| `POST` | `/api/v1/login` | Login and get token |
| `POST` | `/api/v1/logout` | Revoke current token |
| `GET` | `/api/v1/user` | Get authenticated user info |
| `PATCH` | `/api/v1/user/password` | Update authenticated user password |

#### Documents
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/documents` | List docs (search, filter, sort, pagination) |
| `GET` | `/api/v1/documents/{id}` | Get document details |
| `POST` | `/api/v1/documents` | Upload/create document |
| `PATCH` | `/api/v1/documents/{id}` | Update metadata |
| `DELETE` | `/api/v1/documents/{id}` | Delete document |
| `GET` | `/api/v1/documents/{id}/download` | Download file and increment counter |
| `GET` | `/api/v1/documents/{id}/preview` | Preview supported docs inline |

#### Dashboard
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/dashboard/stats` | Get document/download statistics |
| `GET` | `/api/v1/dashboard/activities` | Get recent activity feed |

#### Master Data
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/departments` | List all departments |
| `GET` | `/api/v1/categories` | List all document categories |

# ✨ Core Features
- **RBAC API:** Enforced permissions for Admin, Manager, and Employee.
- **Auth & Session Security:** Token-based authentication via Sanctum.
- **Document Lifecycle Management:** Upload, metadata update, delete, preview, and secure download.
- **Search & Filtering Engine:** Combined filtering for faster document discovery.
- **Auditing:** Document activity tracking and dashboard metrics.

## 🏆 Bonus Features

### Level 1 (+5 points each)
1. Document preview in browser
2. Download statistics dashboard with charts
3. Recent activity feed on dashboard
4. User profile/password update support
5. Sort documents by name, date, downloads, size
6. Pagination (20 documents per page)
