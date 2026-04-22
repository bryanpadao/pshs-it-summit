# Technology Stack

## Backend

- **Framework**: Laravel 11.x
- **Language**: PHP 8.2+
- **Database**: Amazon RDS PostgreSQL 15+
- **ORM**: Eloquent
- **Authentication**: Laravel Socialite (Google OAuth 2.0) + Laravel Sanctum
- **Cache/Sessions**: Amazon ElastiCache Redis

## Frontend

- **Templates**: Laravel Blade
- **JavaScript**: Alpine.js for interactivity
- **CSS**: Tailwind CSS
- **Optional**: Livewire for real-time updates

## AWS Infrastructure

- **Compute**: EC2 (t3.small/medium) with Auto Scaling
- **Load Balancer**: Application Load Balancer
- **Database**: RDS PostgreSQL with Multi-AZ for HA
- **Cache**: ElastiCache Redis
- **Storage**: S3 for PDFs and documents
- **CDN**: CloudFront for static assets
- **Email**: Amazon SES
- **Monitoring**: CloudWatch
- **Networking**: VPC with public/private subnets

## Development Tools

- **Local Environment**: Laravel Sail (Docker)
- **Package Management**: Composer (PHP), NPM (frontend)
- **Asset Compilation**: Laravel Mix
- **Testing**: PHPUnit, Laravel Dusk, Pest PHP
- **Debugging**: Laravel Telescope
- **Version Control**: Git

## Architecture Patterns

- **MVC**: Laravel's Model-View-Controller
- **Service Layer**: Business logic in service classes
- **Repository Pattern**: Data access via Eloquent ORM
- **Policy-Based Authorization**: Laravel policies for RBAC
- **JSONB Storage**: Flexible rating data in PostgreSQL

## Common Commands

### Development
```bash
# Start local environment
./vendor/bin/sail up -d

# Run migrations
php artisan migrate

# Seed database
php artisan db:seed

# Clear caches
php artisan cache:clear
php artisan config:clear
php artisan route:clear
php artisan view:clear

# Compile assets
npm run dev
npm run build
```

### Testing
```bash
# Run all tests
php artisan test

# Run specific test suite
php artisan test --testsuite=Feature

# Run with coverage
php artisan test --coverage

# Browser tests
php artisan dusk
```

### Deployment
```bash
# Optimize for production
composer install --no-dev --optimize-autoloader
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Run migrations
php artisan migrate --force

# Restart queue workers
php artisan queue:restart
```

## Database Conventions

- **Primary Keys**: `id` (BIGSERIAL)
- **Foreign Keys**: `{table}_id` format (e.g., `user_id`, `period_id`)
- **Timestamps**: `created_at`, `updated_at` (automatic)
- **Soft Deletes**: `deleted_at` (when applicable)
- **JSONB Columns**: For flexible data structures (commitment_data, ratings, rater_assignments)
- **Indexes**: On foreign keys, frequently queried columns, and JSONB fields (GIN indexes)

## Coding Standards

- **PSR-12**: PHP coding standard
- **Laravel Conventions**: Follow Laravel naming conventions
- **Type Hints**: Use strict types and return type declarations
- **Validation**: Use Form Requests for input validation
- **Authorization**: Use policies for access control
- **Transactions**: Wrap multi-step operations in DB transactions
- **Caching**: Cache frequently accessed data in Redis
- **Logging**: Log all critical operations to audit_logs table
