# Project Structure

## Overview

This is a Laravel 11.x application following standard Laravel conventions with a service-oriented architecture for business logic.

## Directory Structure

```
/
├── app/
│   ├── Http/
│   │   ├── Controllers/          # MVC controllers
│   │   │   ├── DashboardController.php
│   │   │   ├── IpcrController.php
│   │   │   ├── ReviewController.php
│   │   │   ├── RatingController.php
│   │   │   ├── ReportController.php
│   │   │   └── Admin/            # Admin controllers
│   │   ├── Middleware/           # Custom middleware
│   │   ├── Requests/             # Form request validation
│   │   └── Livewire/             # Livewire components (optional)
│   │
│   ├── Models/                   # Eloquent models
│   │   ├── User.php
│   │   ├── Role.php
│   │   ├── IpcrRecord.php
│   │   ├── Period.php
│   │   ├── Function.php
│   │   └── AuditLog.php
│   │
│   ├── Services/                 # Business logic layer
│   │   ├── AuthenticationService.php
│   │   ├── IpcrService.php
│   │   ├── WorkflowService.php
│   │   ├── RatingService.php
│   │   └── AdminService.php
│   │
│   ├── Policies/                 # Authorization policies
│   │   └── IpcrRecordPolicy.php
│   │
│   ├── Notifications/            # Email notifications
│   ├── Jobs/                     # Queue jobs (PDF generation)
│   └── Exceptions/               # Custom exceptions
│
├── database/
│   ├── migrations/               # Database schema migrations
│   ├── seeders/                  # Database seeders
│   └── factories/                # Model factories for testing
│
├── resources/
│   ├── views/                    # Blade templates
│   │   ├── layouts/              # Layout templates
│   │   ├── components/           # Reusable Blade components
│   │   ├── dashboard/
│   │   ├── ipcr/
│   │   ├── review/
│   │   ├── rating/
│   │   ├── reports/
│   │   └── admin/
│   │
│   ├── css/                      # Tailwind CSS
│   └── js/                       # Alpine.js components
│
├── routes/
│   ├── web.php                   # Web routes
│   ├── api.php                   # API routes (if needed)
│   └── console.php               # Artisan commands
│
├── tests/
│   ├── Unit/                     # Unit tests (services, models)
│   ├── Feature/                  # Feature tests (HTTP, workflows)
│   ├── Integration/              # Integration tests
│   ├── Browser/                  # Dusk browser tests
│   └── Property/                 # Property-based tests
│
├── config/                       # Configuration files
├── public/                       # Public assets (compiled CSS/JS)
├── storage/                      # Logs, cache, sessions
└── vendor/                       # Composer dependencies
```

## Key Architectural Layers

### 1. Controllers (app/Http/Controllers/)
- Handle HTTP requests and responses
- Delegate business logic to services
- Return views or JSON responses
- Keep thin - no business logic

### 2. Services (app/Services/)
- Contain all business logic
- Handle database transactions
- Interact with multiple models
- Called by controllers

### 3. Models (app/Models/)
- Eloquent ORM models
- Define relationships
- Contain model-specific logic only
- No business logic

### 4. Policies (app/Policies/)
- Authorization logic
- Row-level access control
- Called via Gate facade or middleware

### 5. Form Requests (app/Http/Requests/)
- Input validation rules
- Authorization checks
- Custom error messages

## Database Schema Organization

### Core Tables
- `users` - Employee information and organizational structure
- `roles` - Role definitions with permissions (JSONB)
- `user_roles` - Many-to-many user-role assignments

### IPCR Tables
- `ipcr_records` - Main IPCR data with JSONB for ratings
- `functions` - Function definitions (Strategic, Core, Support) with weights
- `periods` - Evaluation period management

### System Tables
- `audit_logs` - Complete audit trail with JSONB details

## JSONB Data Structures

### commitment_data (in ipcr_records)
```json
{
  "strategic": [{"id": "s1", "description": "...", "indicators": [...], "timeline": "..."}],
  "core": [{"id": "c1", "description": "...", "indicators": [...], "timeline": "..."}],
  "support": [{"id": "sp1", "description": "...", "indicators": [...], "timeline": "..."}]
}
```

### Rating columns (self_rating, supervisor_rating, etc.)
```json
{
  "strategic": {"s1": 5},
  "core": {"c1": 4},
  "support": {"sp1": 5}
}
```

### rater_assignments
```json
{
  "supervisor": "email@pshs.edu.ph",
  "committee_chair": "email@pshs.edu.ph",
  "director": "email@pshs.edu.ph"
}
```

## Naming Conventions

### Controllers
- Singular resource name: `IpcrController`, `UserController`
- RESTful method names: `index`, `create`, `store`, `show`, `edit`, `update`, `destroy`

### Models
- Singular: `User`, `IpcrRecord`, `Period`
- Table names plural: `users`, `ipcr_records`, `periods`

### Services
- Descriptive names: `IpcrService`, `WorkflowService`, `RatingService`
- Methods are verbs: `createIPCR()`, `approveCommitment()`, `calculateFinalScore()`

### Routes
- RESTful naming: `/ipcr`, `/ipcr/{id}`, `/ipcr/{id}/edit`
- Nested resources: `/review/{recordId}/approve`

### Blade Views
- Lowercase with hyphens: `ipcr-form.blade.php`, `review-queue.blade.php`
- Organized by feature: `views/ipcr/`, `views/admin/`

## Configuration Files

- `.env` - Environment variables (not committed)
- `config/database.php` - Database connections
- `config/cache.php` - Redis cache configuration
- `config/services.php` - Google OAuth credentials
- `config/filesystems.php` - S3 storage configuration

## Important Notes

- All business logic goes in Services, not Controllers
- Use database transactions for multi-step operations
- Always use policies for authorization checks
- Cache frequently accessed data in Redis
- Log critical operations to audit_logs table
- Use JSONB for flexible data structures
- Follow PSR-12 coding standards
- Write tests for all service methods
