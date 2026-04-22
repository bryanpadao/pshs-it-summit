# IPCR Management System - Technical Design

## Overview

The IPCR (Individual Performance Commitment and Review) Management System is a web-based application designed to digitize and streamline the performance evaluation process for Philippine Science High School – Zamboanga Regional Campus (PSHS-ZRC). The system replaces the current paper-based IPCR process for 90 employees.

The system supports two phases per evaluation period:
1. **Commitment Phase**: Employees set performance targets and supervisors approve them
2. **Review Phase**: Multiple raters evaluate employee performance against committed targets

It manages complex organizational hierarchies with six user roles (Employee, Supervisor, Committee Chairperson, Department/Unit Chief, Director, Admin) and implements row-level security for rater assignments based on organizational structure. The rating system uses weighted functions (Strategic 30%, Core 40%, Support 30%) with score calculation capabilities.

**Technology Stack:**
- **Backend**: Laravel 11.x with PHP 8.2+
- **Database**: Amazon RDS PostgreSQL 15+
- **File Storage**: Amazon S3 for PDFs and MOV documents
- **CDN**: CloudFront for static assets
- **Cache/Sessions**: Amazon ElastiCache Redis
- **Authentication**: Laravel Socialite (Google OAuth) + Laravel Sanctum
- **Frontend**: Blade templates, Alpine.js, Tailwind CSS
- **Hosting**: AWS EC2 (application), RDS (database), S3 (storage)
- **Email**: Amazon SES for notifications
- **Monitoring**: CloudWatch

Key technical challenges include: managing concurrent database access with proper transaction isolation, implementing row-level security for rater assignments using Laravel policies, handling complex calculations with multiple weighted components, providing audit trails for administrative oversight, and ensuring cost-effective AWS resource utilization.

## System Architecture

### High-Level Architecture

```mermaid
graph TD
    A[User Browser] --> B[CloudFront CDN]
    B --> C[Laravel Application on EC2]
    C --> D[Application Load Balancer]
    D --> E[EC2 Auto Scaling Group]
    
    E --> F[Laravel Controllers]
    F --> G[Service Layer]
    
    G --> H[Authentication Service]
    G --> I[IPCR Service]
    G --> J[Workflow Service]
    G --> K[Rating Service]
    G --> L[Admin Service]
    
    H --> M[Eloquent ORM]
    I --> M
    J --> M
    K --> M
    L --> M
    
    M --> N[Amazon RDS PostgreSQL]
    
    C --> O[ElastiCache Redis]
    C --> P[Amazon S3]
    C --> Q[Amazon SES]
    
    R[CloudWatch] --> C
    R --> N
    R --> O
```

### AWS Infrastructure Components

**Compute:**
- **EC2 Instances**: t3.small or t3.medium for application hosting
- **Auto Scaling Group**: 1-3 instances based on load
- **Application Load Balancer**: Distributes traffic across EC2 instances

**Database:**
- **RDS PostgreSQL 15+**: db.t3.micro or db.t3.small with Multi-AZ for HA
- **Automated Backups**: Daily snapshots with 7-day retention
- **Read Replicas**: Optional for read-heavy workloads

**Storage:**
- **S3 Bucket**: PDF reports and MOV documents
- **S3 Lifecycle Policies**: Archive old files to Glacier after 2 years
- **CloudFront**: CDN for static assets and S3 content delivery

**Caching & Sessions:**
- **ElastiCache Redis**: cache.t3.micro for session storage and application caching
- **Session Management**: Redis-backed sessions for horizontal scaling

**Networking:**
- **VPC**: Isolated network with public and private subnets
- **Security Groups**: Restrict access to EC2, RDS, and Redis
- **NAT Gateway**: Outbound internet access for private subnets

**Monitoring & Logging:**
- **CloudWatch**: Application logs, metrics, and alarms
- **CloudWatch Alarms**: CPU, memory, disk, and database monitoring
- **CloudWatch Logs**: Centralized log aggregation

### Architecture Principles

1. **MVC Architecture**: Laravel's Model-View-Controller pattern for separation of concerns
2. **Relational Database**: PostgreSQL with ACID compliance and proper schema design
3. **Role-Based Access Control**: Authentication via Google OAuth with Laravel policies
4. **Service Layer Pattern**: Business logic encapsulated in service classes
5. **Repository Pattern**: Data access abstraction using Eloquent ORM
6. **Caching Strategy**: Redis for sessions, query results, and application cache
7. **Horizontal Scalability**: Stateless application design with load balancing
8. **Audit Trail**: All critical operations logged to audit_logs table
9. **Cost Optimization**: AWS free tier eligible, estimated $35-50/month basic, $70-90/month with HA

## Main Workflow Sequence

```mermaid
sequenceDiagram
    participant E as Employee
    participant S as Supervisor
    participant C as Committee Chair
    participant D as Director
    participant App as Laravel App
    participant DB as PostgreSQL
    participant Cache as Redis
    participant Storage as S3
    
    Note over E,Storage: Phase 1 - Commitment
    E->>App: Login via Google OAuth
    App->>DB: Fetch User & Roles
    DB-->>App: User Record
    App->>Cache: Store Session
    E->>App: Submit Performance Targets
    App->>DB: INSERT IPCR Record (Status: Draft)
    E->>App: Finalize Commitment
    App->>DB: UPDATE Status (PendingSupervisor)
    App->>Cache: Invalidate User Cache
    
    S->>App: Review Employee Commitment
    App->>DB: SELECT IPCR Record
    App->>Cache: Cache Record
    S->>App: Approve/Reject Commitment
    App->>DB: UPDATE Status & Rater Assignment
    App->>DB: INSERT Audit Log
    
    Note over E,Storage: Phase 2 - Review (After Period Ends)
    E->>App: Submit Self-Rating
    App->>DB: UPDATE Self-Ratings (JSONB)
    S->>App: Submit Supervisor Rating
    App->>DB: UPDATE Supervisor Ratings (JSONB)
    C->>App: Submit Committee Rating
    App->>DB: UPDATE Committee Ratings (JSONB)
    D->>App: Submit Final Director Rating
    App->>DB: UPDATE Director Ratings (JSONB)
    App->>App: Compute Final Scores
    App->>DB: UPDATE Final Scores
    App->>App: Generate PDF Report
    App->>Storage: Store PDF in S3
    Storage-->>App: PDF URL
    App->>DB: UPDATE PDF URL
```

## Data Model

### PostgreSQL Database Schema

The system uses a relational PostgreSQL database with proper normalization and foreign key constraints.

#### 1. users Table
Stores employee information and organizational structure.

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) UNIQUE NOT NULL, -- Email address
    name VARCHAR(255) NOT NULL,
    position VARCHAR(255) NOT NULL,
    department VARCHAR(255) NOT NULL,
    supervisor_id VARCHAR(255), -- References users.user_id
    is_active BOOLEAN DEFAULT true,
    google_id VARCHAR(255) UNIQUE, -- Google OAuth ID
    avatar_url TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (supervisor_id) REFERENCES users(user_id) ON DELETE SET NULL
);

CREATE INDEX idx_users_user_id ON users(user_id);
CREATE INDEX idx_users_supervisor_id ON users(supervisor_id);
CREATE INDEX idx_users_department ON users(department);
CREATE INDEX idx_users_is_active ON users(is_active);
```

#### 2. roles Table
Defines role-based permissions.

```sql
CREATE TABLE roles (
    id BIGSERIAL PRIMARY KEY,
    role_id VARCHAR(50) UNIQUE NOT NULL,
    role_name VARCHAR(100) NOT NULL,
    permissions JSONB NOT NULL, -- Array of permission strings
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_roles_role_id ON roles(role_id);
```

#### 3. user_roles Table
Many-to-many relationship between users and roles.

```sql
CREATE TABLE user_roles (
    id BIGSERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    role_id VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(role_id) ON DELETE CASCADE,
    UNIQUE(user_id, role_id)
);

CREATE INDEX idx_user_roles_user_id ON user_roles(user_id);
CREATE INDEX idx_user_roles_role_id ON user_roles(role_id);
```

#### 4. ipcr_records Table
Main table for IPCR data with JSONB for flexible rating storage.

```sql
CREATE TABLE ipcr_records (
    id BIGSERIAL PRIMARY KEY,
    record_id VARCHAR(100) UNIQUE NOT NULL,
    employee_id VARCHAR(255) NOT NULL,
    period_id VARCHAR(100) NOT NULL,
    status VARCHAR(50) NOT NULL, -- Draft, PendingSupervisor, Approved, InReview, Completed, Rejected
    commitment_data JSONB, -- Performance targets structure
    self_rating JSONB, -- Self-assessment ratings
    supervisor_rating JSONB, -- Supervisor ratings
    committee_rating JSONB, -- Committee ratings
    director_rating JSONB, -- Director ratings
    final_score DECIMAL(5,2), -- Computed final score
    rater_assignments JSONB, -- Assigned rater user IDs
    rejection_reason TEXT,
    pdf_url TEXT, -- S3 URL for generated PDF
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY (employee_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (period_id) REFERENCES periods(period_id) ON DELETE CASCADE,
    UNIQUE(employee_id, period_id)
);

CREATE INDEX idx_ipcr_records_record_id ON ipcr_records(record_id);
CREATE INDEX idx_ipcr_records_employee_id ON ipcr_records(employee_id);
CREATE INDEX idx_ipcr_records_period_id ON ipcr_records(period_id);
CREATE INDEX idx_ipcr_records_status ON ipcr_records(status);
CREATE INDEX idx_ipcr_records_created_at ON ipcr_records(created_at);

-- GIN index for JSONB queries
CREATE INDEX idx_ipcr_records_commitment_data ON ipcr_records USING GIN (commitment_data);
CREATE INDEX idx_ipcr_records_rater_assignments ON ipcr_records USING GIN (rater_assignments);
```

#### 5. functions Table
Defines the three function categories and their weights.

```sql
CREATE TABLE functions (
    id BIGSERIAL PRIMARY KEY,
    function_id VARCHAR(50) UNIQUE NOT NULL,
    function_name VARCHAR(100) NOT NULL, -- Strategic, Core, Support
    weight DECIMAL(4,3) NOT NULL, -- 0.300, 0.400, 0.300
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CHECK (weight >= 0 AND weight <= 1)
);

CREATE INDEX idx_functions_function_id ON functions(function_id);
```

#### 6. periods Table
Manages evaluation periods.

```sql
CREATE TABLE periods (
    id BIGSERIAL PRIMARY KEY,
    period_id VARCHAR(100) UNIQUE NOT NULL,
    period_name VARCHAR(255) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    commitment_deadline DATE NOT NULL,
    review_deadline DATE NOT NULL,
    status VARCHAR(50) NOT NULL, -- Active, Closed
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CHECK (start_date < end_date),
    CHECK (commitment_deadline < review_deadline)
);

CREATE INDEX idx_periods_period_id ON periods(period_id);
CREATE INDEX idx_periods_status ON periods(status);
CREATE INDEX idx_periods_dates ON periods(start_date, end_date);
```

#### 7. audit_logs Table
Tracks all system operations for accountability.

```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    log_id VARCHAR(100) UNIQUE NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id VARCHAR(255) NOT NULL,
    action VARCHAR(100) NOT NULL,
    record_id VARCHAR(100),
    details JSONB,
    ip_address INET,
    user_agent TEXT,
    
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);

CREATE INDEX idx_audit_logs_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);
CREATE INDEX idx_audit_logs_record_id ON audit_logs(record_id);
CREATE INDEX idx_audit_logs_details ON audit_logs USING GIN (details);
```

### JSONB Structure Examples

#### commitment_data Structure
```json
{
  "strategic": [
    {
      "id": "s1",
      "description": "Develop new curriculum framework",
      "indicators": ["Framework document completed", "Stakeholder approval obtained"],
      "timeline": "Q1-Q2 2024"
    }
  ],
  "core": [
    {
      "id": "c1",
      "description": "Teach 6 sections of Physics",
      "indicators": ["90% student passing rate", "Positive student feedback"],
      "timeline": "Semester 1"
    }
  ],
  "support": [
    {
      "id": "sp1",
      "description": "Participate in faculty meetings",
      "indicators": ["100% attendance", "Active participation"],
      "timeline": "Throughout period"
    }
  ]
}
```

#### Rating Structure (self_rating, supervisor_rating, etc.)
```json
{
  "strategic": {
    "s1": 5
  },
  "core": {
    "c1": 4
  },
  "support": {
    "sp1": 5
  }
}
```

#### rater_assignments Structure
```json
{
  "supervisor": "supervisor@pshs.edu.ph",
  "committee_chair": "chair@pshs.edu.ph",
  "director": "director@pshs.edu.ph"
}
```

### Database Migrations

Laravel migrations will be used to version control schema changes:

```php
// Example migration structure
Schema::create('ipcr_records', function (Blueprint $table) {
    $table->id();
    $table->string('record_id', 100)->unique();
    $table->string('employee_id');
    $table->string('period_id', 100);
    $table->string('status', 50);
    $table->jsonb('commitment_data')->nullable();
    $table->jsonb('self_rating')->nullable();
    $table->jsonb('supervisor_rating')->nullable();
    $table->jsonb('committee_rating')->nullable();
    $table->jsonb('director_rating')->nullable();
    $table->decimal('final_score', 5, 2)->nullable();
    $table->jsonb('rater_assignments')->nullable();
    $table->text('rejection_reason')->nullable();
    $table->text('pdf_url')->nullable();
    $table->timestamps();
    
    $table->foreign('employee_id')->references('user_id')->on('users')->onDelete('cascade');
    $table->foreign('period_id')->references('period_id')->on('periods')->onDelete('cascade');
    $table->unique(['employee_id', 'period_id']);
});
```

## Service Layer Design

### Authentication Service

**Purpose**: Manages user authentication and authorization using Laravel Socialite and Sanctum.

**Technology Stack**:
- Laravel Socialite for Google OAuth 2.0
- Laravel Sanctum for session management
- Redis for session storage

**Key Functions**:
- `getCurrentUser()`: Returns authenticated user from session
- `getUserRoles(userId)`: Fetches user roles via Eloquent relationships
- `hasPermission(userId, permission)`: Checks if user has specific permission (cached in Redis)
- `canAccessRecord(userId, recordId)`: Validates row-level access using Laravel policies

**Implementation Details**:
```php
class AuthenticationService
{
    public function getCurrentUser(): ?User
    {
        return Auth::user();
    }
    
    public function getUserRoles(string $userId): Collection
    {
        return Cache::remember("user_roles_{$userId}", 3600, function () use ($userId) {
            return User::where('user_id', $userId)
                ->with('roles')
                ->first()
                ->roles;
        });
    }
    
    public function hasPermission(string $userId, string $permission): bool
    {
        $roles = $this->getUserRoles($userId);
        return $roles->flatMap->permissions->contains($permission);
    }
    
    public function canAccessRecord(string $userId, string $recordId): bool
    {
        $user = User::where('user_id', $userId)->first();
        $record = IpcrRecord::where('record_id', $recordId)->first();
        
        return Gate::forUser($user)->allows('view', $record);
    }
}
```

**Security Model**:
- Employees can only access their own IPCR records
- Supervisors can access records of their direct reports
- Committee chairs can access records where they are assigned as raters
- Directors can access all records in their department
- Admins have full access

**Caching Strategy**:
- User roles cached in Redis for 1 hour
- Permissions cached per session
- Cache invalidated on role updates

### IPCR Service

**Purpose**: Core business logic for IPCR record management using Eloquent ORM.

**Key Functions**:
- `createIPCR(employeeId, periodId)`: Creates new IPCR record with transaction
- `getIPCR(recordId)`: Retrieves IPCR record with policy authorization
- `updateCommitment(recordId, commitmentData)`: Updates performance targets (JSONB)
- `finalizeCommitment(recordId)`: Submits commitment for supervisor approval
- `getEmployeeIPCRs(employeeId, periodId)`: Lists employee's IPCR records
- `getSupervisorIPCRs(supervisorId, periodId)`: Lists records for supervisor review

**Implementation Details**:
```php
class IpcrService
{
    public function createIPCR(string $employeeId, string $periodId): IpcrRecord
    {
        return DB::transaction(function () use ($employeeId, $periodId) {
            // Check for existing record
            $existing = IpcrRecord::where('employee_id', $employeeId)
                ->where('period_id', $periodId)
                ->first();
                
            if ($existing) {
                throw new DuplicateRecordException();
            }
            
            $record = IpcrRecord::create([
                'record_id' => Str::uuid(),
                'employee_id' => $employeeId,
                'period_id' => $periodId,
                'status' => 'Draft',
                'commitment_data' => null,
            ]);
            
            AuditLog::create([
                'log_id' => Str::uuid(),
                'user_id' => $employeeId,
                'action' => 'ipcr_created',
                'record_id' => $record->record_id,
                'details' => ['period_id' => $periodId],
            ]);
            
            return $record;
        });
    }
    
    public function updateCommitment(string $recordId, array $commitmentData): IpcrRecord
    {
        return DB::transaction(function () use ($recordId, $commitmentData) {
            $record = IpcrRecord::where('record_id', $recordId)->lockForUpdate()->first();
            
            if ($record->status !== 'Draft') {
                throw new InvalidStatusException();
            }
            
            $record->commitment_data = $commitmentData;
            $record->save();
            
            return $record;
        });
    }
}
```

**Business Rules**:
- Only one active IPCR per employee per period (enforced by unique constraint)
- Commitments can only be edited in Draft status
- Finalized commitments require supervisor approval
- All operations wrapped in database transactions

**Database Optimization**:
- Eager loading of relationships to prevent N+1 queries
- JSONB indexing for fast commitment data queries
- Query result caching for frequently accessed records

### Workflow Service

**Purpose**: Manages IPCR workflow state transitions with proper transaction handling.

**Key Functions**:
- `approveCommitment(recordId, supervisorId)`: Approves commitment and assigns raters
- `rejectCommitment(recordId, supervisorId, reason)`: Rejects commitment with feedback
- `assignRaters(recordId)`: Determines and assigns raters based on org structure
- `getWorkflowStatus(recordId)`: Returns current workflow state
- `canTransition(recordId, fromStatus, toStatus)`: Validates state transition

**Implementation Details**:
```php
class WorkflowService
{
    public function approveCommitment(string $recordId, string $supervisorId): IpcrRecord
    {
        return DB::transaction(function () use ($recordId, $supervisorId) {
            $record = IpcrRecord::where('record_id', $recordId)->lockForUpdate()->first();
            
            if ($record->status !== 'PendingSupervisor') {
                throw new InvalidTransitionException();
            }
            
            $record->status = 'Approved';
            $record->save();
            
            // Assign raters
            $this->assignRaters($recordId);
            
            AuditLog::create([
                'log_id' => Str::uuid(),
                'user_id' => $supervisorId,
                'action' => 'commitment_approved',
                'record_id' => $recordId,
            ]);
            
            return $record;
        });
    }
    
    private function assignRaters(string $recordId): void
    {
        $record = IpcrRecord::where('record_id', $recordId)->first();
        $employee = User::where('user_id', $record->employee_id)->first();
        
        $raters = [
            'supervisor' => $employee->supervisor_id,
            'director' => $this->getDirector($employee->department),
        ];
        
        // Assign committee chair if applicable
        if ($this->needsCommitteeChair($employee)) {
            $raters['committee_chair'] = $this->getCommitteeChair($employee);
        }
        
        $record->rater_assignments = $raters;
        $record->save();
    }
}
```

**Workflow States**:
1. Draft → Employee editing commitment
2. PendingSupervisor → Awaiting supervisor approval
3. Approved → Commitment approved, awaiting review phase
4. InReview → Review phase active, collecting ratings
5. Completed → All ratings submitted, final score calculated
6. Rejected → Commitment rejected, returned to employee

**Transaction Management**:
- All state transitions wrapped in database transactions
- Pessimistic locking (lockForUpdate) to prevent race conditions
- Automatic rollback on exceptions

### Rating Service

**Purpose**: Handles rating submission and score calculation with JSONB storage.

**Key Functions**:
- `submitSelfRating(recordId, ratings)`: Employee submits self-assessment
- `submitSupervisorRating(recordId, ratings)`: Supervisor submits rating
- `submitCommitteeRating(recordId, ratings)`: Committee chair submits rating
- `submitDirectorRating(recordId, ratings)`: Director submits final rating
- `calculateFinalScore(recordId)`: Computes weighted final score
- `validateRating(rating)`: Ensures rating values are within valid range

**Implementation Details**:
```php
class RatingService
{
    public function submitSupervisorRating(string $recordId, array $ratings): IpcrRecord
    {
        return DB::transaction(function () use ($recordId, $ratings) {
            $record = IpcrRecord::where('record_id', $recordId)->lockForUpdate()->first();
            
            if ($record->status !== 'InReview') {
                throw new InvalidStatusException();
            }
            
            $this->validateRating($ratings);
            
            $record->supervisor_rating = $ratings;
            $record->save();
            
            // Check if all ratings complete
            if ($this->allRatingsComplete($record)) {
                $this->calculateFinalScore($recordId);
            }
            
            return $record;
        });
    }
    
    public function calculateFinalScore(string $recordId): void
    {
        $record = IpcrRecord::where('record_id', $recordId)->first();
        $functions = Function::all()->keyBy('function_id');
        
        $scores = [];
        foreach (['strategic', 'core', 'support'] as $functionType) {
            $scores[$functionType] = $this->calculateFunctionAverage($record, $functionType);
        }
        
        $finalScore = 
            ($scores['strategic'] * $functions['strategic']->weight) +
            ($scores['core'] * $functions['core']->weight) +
            ($scores['support'] * $functions['support']->weight);
        
        $record->final_score = round($finalScore, 2);
        $record->status = 'Completed';
        $record->save();
    }
}
```

**Score Calculation**:
```
Final Score = (Strategic Score × 0.30) + (Core Score × 0.40) + (Support Score × 0.30)

Where each function score is the average of:
- Self-rating (informational, not weighted)
- Supervisor rating (primary weight)
- Committee rating (if assigned)
- Director rating (final authority)
```

**JSONB Advantages**:
- Flexible rating structure without schema changes
- Fast queries with GIN indexes
- Native PostgreSQL JSON operators for aggregation

### Admin Service

**Purpose**: Administrative functions for system management.

**Key Functions**:
- `createPeriod(periodData)`: Creates new evaluation period
- `closePeriod(periodId)`: Closes evaluation period
- `getUserList()`: Returns all users for admin management
- `updateUserRoles(userId, roles)`: Modifies user role assignments
- `getAuditLog(filters)`: Retrieves audit log entries with pagination
- `generateReport(periodId)`: Generates system-wide reports

**Implementation Details**:
```php
class AdminService
{
    public function createPeriod(array $periodData): Period
    {
        return DB::transaction(function () use ($periodData) {
            // Validate only one active period
            $activePeriod = Period::where('status', 'Active')->first();
            if ($activePeriod) {
                throw new ActivePeriodExistsException();
            }
            
            $period = Period::create([
                'period_id' => Str::uuid(),
                'period_name' => $periodData['name'],
                'start_date' => $periodData['start_date'],
                'end_date' => $periodData['end_date'],
                'commitment_deadline' => $periodData['commitment_deadline'],
                'review_deadline' => $periodData['review_deadline'],
                'status' => 'Active',
            ]);
            
            AuditLog::create([
                'log_id' => Str::uuid(),
                'user_id' => Auth::user()->user_id,
                'action' => 'period_created',
                'record_id' => $period->period_id,
                'details' => $periodData,
            ]);
            
            return $period;
        });
    }
    
    public function getAuditLog(array $filters): LengthAwarePaginator
    {
        $query = AuditLog::query();
        
        if (isset($filters['user_id'])) {
            $query->where('user_id', $filters['user_id']);
        }
        
        if (isset($filters['action'])) {
            $query->where('action', $filters['action']);
        }
        
        if (isset($filters['date_from'])) {
            $query->where('timestamp', '>=', $filters['date_from']);
        }
        
        if (isset($filters['date_to'])) {
            $query->where('timestamp', '<=', $filters['date_to']);
        }
        
        return $query->orderBy('timestamp', 'desc')->paginate(50);
    }
}
```

**Caching Strategy**:
- Function weights cached indefinitely (invalidated on update)
- User list cached for 5 minutes
- Audit logs not cached (always fresh data)

## User Interface Design

### Web Application Structure

The system uses Laravel Blade templates with Alpine.js for reactivity and Tailwind CSS for styling.

**Technology Stack**:
- **Blade Templates**: Server-side rendering with component reusability
- **Alpine.js**: Lightweight JavaScript framework for interactivity
- **Tailwind CSS**: Utility-first CSS framework for responsive design
- **Livewire** (optional): For real-time updates without full page reloads

**Pages**:
1. **Dashboard** (`/dashboard`): Overview of user's IPCR records and pending actions
2. **IPCR Form** (`/ipcr/create`, `/ipcr/{id}/edit`): Create/edit commitment and view ratings
3. **Review Queue** (`/review`): List of records awaiting user's rating (for raters)
4. **Reports** (`/reports`): View completed IPCRs and download PDFs
5. **Admin Panel** (`/admin`): System administration (admin role only)
   - User Management (`/admin/users`)
   - Period Management (`/admin/periods`)
   - Audit Logs (`/admin/audit`)
   - System Configuration (`/admin/config`)

**Routing Structure**:
```php
// routes/web.php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');
    
    Route::prefix('ipcr')->group(function () {
        Route::get('/create', [IpcrController::class, 'create'])->name('ipcr.create');
        Route::post('/', [IpcrController::class, 'store'])->name('ipcr.store');
        Route::get('/{recordId}', [IpcrController::class, 'show'])->name('ipcr.show');
        Route::get('/{recordId}/edit', [IpcrController::class, 'edit'])->name('ipcr.edit');
        Route::put('/{recordId}', [IpcrController::class, 'update'])->name('ipcr.update');
        Route::post('/{recordId}/finalize', [IpcrController::class, 'finalize'])->name('ipcr.finalize');
    });
    
    Route::prefix('review')->group(function () {
        Route::get('/', [ReviewController::class, 'index'])->name('review.index');
        Route::post('/{recordId}/approve', [ReviewController::class, 'approve'])->name('review.approve');
        Route::post('/{recordId}/reject', [ReviewController::class, 'reject'])->name('review.reject');
    });
    
    Route::prefix('rating')->group(function () {
        Route::get('/{recordId}', [RatingController::class, 'show'])->name('rating.show');
        Route::post('/{recordId}/submit', [RatingController::class, 'submit'])->name('rating.submit');
    });
    
    Route::prefix('reports')->group(function () {
        Route::get('/', [ReportController::class, 'index'])->name('reports.index');
        Route::get('/{recordId}/pdf', [ReportController::class, 'generatePdf'])->name('reports.pdf');
    });
    
    Route::middleware(['role:admin'])->prefix('admin')->group(function () {
        Route::resource('users', UserController::class);
        Route::resource('periods', PeriodController::class);
        Route::get('audit', [AuditController::class, 'index'])->name('admin.audit');
        Route::get('config', [ConfigController::class, 'index'])->name('admin.config');
        Route::put('config', [ConfigController::class, 'update'])->name('admin.config.update');
    });
});
```

### Form Design

The IPCR form is divided into three sections corresponding to the three functions:

**Strategic Function (30%)**:
- List of strategic performance targets
- Each target has: description, success indicators, timeline
- Rating scale: 1-5 (Outstanding, Very Satisfactory, Satisfactory, Unsatisfactory, Poor)

**Core Function (40%)**:
- List of core job responsibilities
- Each responsibility has: description, success indicators, timeline
- Same rating scale as Strategic

**Support Function (30%)**:
- List of support activities
- Each activity has: description, success indicators, timeline
- Same rating scale as Strategic

**Form Behavior**:
- Dynamic add/remove of targets within each function (Alpine.js)
- Auto-save to prevent data loss (AJAX every 30 seconds)
- Validation before submission (client-side and server-side)
- Read-only mode for raters (shows commitment, allows rating input)

**Example Blade Component**:
```blade
<!-- resources/views/components/ipcr-function-section.blade.php -->
<div x-data="functionSection()" class="bg-white shadow rounded-lg p-6 mb-6">
    <h3 class="text-lg font-semibold mb-4">{{ $functionName }} Function ({{ $weight }}%)</h3>
    
    <template x-for="(target, index) in targets" :key="index">
        <div class="border rounded p-4 mb-4">
            <input type="text" 
                   x-model="target.description" 
                   placeholder="Performance Target Description"
                   class="w-full border rounded px-3 py-2 mb-2">
            
            <textarea x-model="target.indicators" 
                      placeholder="Success Indicators"
                      class="w-full border rounded px-3 py-2 mb-2"></textarea>
            
            <input type="text" 
                   x-model="target.timeline" 
                   placeholder="Timeline"
                   class="w-full border rounded px-3 py-2 mb-2">
            
            <button @click="removeTarget(index)" 
                    class="text-red-600 hover:text-red-800">
                Remove Target
            </button>
        </div>
    </template>
    
    <button @click="addTarget()" 
            class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-700">
        Add Target
    </button>
</div>

<script>
function functionSection() {
    return {
        targets: [],
        addTarget() {
            this.targets.push({ description: '', indicators: '', timeline: '' });
        },
        removeTarget(index) {
            this.targets.splice(index, 1);
        }
    }
}
</script>
```

### Responsive Design

**Breakpoints** (Tailwind CSS):
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

**Mobile Optimizations**:
- Collapsible navigation menu
- Stacked form layouts
- Touch-friendly buttons (min 44px height)
- Simplified tables with horizontal scroll

### Real-Time Features (Optional with Livewire)

**Auto-Save**:
```php
// app/Http/Livewire/IpcrForm.php
class IpcrForm extends Component
{
    public $recordId;
    public $commitmentData;
    
    protected $listeners = ['autoSave'];
    
    public function autoSave()
    {
        $this->validate();
        
        $this->ipcrService->updateCommitment($this->recordId, $this->commitmentData);
        
        $this->emit('saved');
    }
    
    public function render()
    {
        return view('livewire.ipcr-form');
    }
}
```

## Security Considerations

### Authentication
- **Google OAuth 2.0**: Laravel Socialite for user authentication
- **Session Management**: Redis-backed sessions for horizontal scaling
- **CSRF Protection**: Laravel's built-in CSRF token validation
- **Password-less**: No password storage required (OAuth only)

### Authorization
- **Role-Based Access Control (RBAC)**: Laravel policies and gates
- **Row-Level Security**: Policy-based authorization for IPCR records
- **Permission Checks**: Middleware and policy checks on every request
- **Admin Separation**: Dedicated middleware for admin-only routes

**Example Policy**:
```php
// app/Policies/IpcrRecordPolicy.php
class IpcrRecordPolicy
{
    public function view(User $user, IpcrRecord $record): bool
    {
        // Employee can view own record
        if ($user->user_id === $record->employee_id) {
            return true;
        }
        
        // Supervisor can view direct report's record
        if ($user->user_id === $record->employee->supervisor_id) {
            return true;
        }
        
        // Rater can view assigned record
        $raters = $record->rater_assignments ?? [];
        if (in_array($user->user_id, $raters)) {
            return true;
        }
        
        // Director can view department records
        if ($user->hasRole('director') && $user->department === $record->employee->department) {
            return true;
        }
        
        // Admin can view all
        if ($user->hasRole('admin')) {
            return true;
        }
        
        return false;
    }
}
```

### Data Protection
- **Encryption at Rest**: AWS RDS encryption enabled
- **Encryption in Transit**: HTTPS/TLS for all connections
- **Database Credentials**: Stored in AWS Secrets Manager
- **Environment Variables**: .env file not committed to version control
- **S3 Bucket Security**: Private buckets with signed URLs for PDF access
- **VPC Isolation**: Database and Redis in private subnets

### Input Validation
- **Client-Side Validation**: Alpine.js for user experience
- **Server-Side Validation**: Laravel Form Requests for security
- **SQL Injection Prevention**: Eloquent ORM with parameterized queries
- **XSS Prevention**: Blade template automatic escaping
- **CSRF Protection**: Laravel's CSRF middleware

**Example Form Request**:
```php
// app/Http/Requests/UpdateCommitmentRequest.php
class UpdateCommitmentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return Gate::allows('update', $this->route('record'));
    }
    
    public function rules(): array
    {
        return [
            'commitment_data' => 'required|array',
            'commitment_data.strategic' => 'required|array|min:1',
            'commitment_data.core' => 'required|array|min:1',
            'commitment_data.support' => 'required|array|min:1',
            'commitment_data.*.*.description' => 'required|string|max:1000',
            'commitment_data.*.*.indicators' => 'required|array',
            'commitment_data.*.*.timeline' => 'required|string|max:255',
        ];
    }
}
```

### AWS Security Best Practices
- **IAM Roles**: EC2 instance roles for AWS service access (no hardcoded credentials)
- **Security Groups**: Whitelist-based firewall rules
- **Network ACLs**: Additional network layer security
- **CloudWatch Alarms**: Monitoring for suspicious activity
- **AWS WAF** (optional): Web application firewall for DDoS protection
- **Secrets Manager**: Secure storage for database credentials and API keys

### Audit Logging
- **Comprehensive Logging**: All critical operations logged to audit_logs table
- **IP Address Tracking**: Record user IP for security analysis
- **User Agent Tracking**: Detect unusual client patterns
- **Immutable Logs**: Audit logs cannot be deleted or modified
- **Log Retention**: Minimum 1 year retention for compliance

## Performance Considerations

### Optimization Strategies

**1. Database Query Optimization**
- **Eager Loading**: Prevent N+1 queries with Eloquent relationships
  ```php
  $records = IpcrRecord::with(['employee', 'period', 'employee.roles'])->get();
  ```
- **Query Caching**: Cache frequently accessed data in Redis
  ```php
  Cache::remember('active_period', 3600, fn() => Period::where('status', 'Active')->first());
  ```
- **Database Indexing**: Strategic indexes on foreign keys and query columns
- **JSONB Indexing**: GIN indexes for fast JSONB queries
- **Connection Pooling**: RDS connection pooling for efficient database connections

**2. Caching Strategy**
- **Redis Cache Layers**:
  - Session data (TTL: session lifetime)
  - User roles and permissions (TTL: 1 hour)
  - Function weights (TTL: indefinite, invalidated on update)
  - Active period (TTL: 1 hour)
  - Query results (TTL: 5-15 minutes)

**3. Asset Optimization**
- **CloudFront CDN**: Serve static assets (CSS, JS, images) from edge locations
- **Asset Compilation**: Laravel Mix for minification and bundling
- **Lazy Loading**: Load images and components on demand
- **Browser Caching**: Set appropriate cache headers for static assets

**4. Application-Level Optimization**
- **Opcode Caching**: OPcache enabled for PHP bytecode caching
- **Queue Workers**: Offload heavy tasks (PDF generation, email) to queues
  ```php
  GeneratePdfJob::dispatch($recordId)->onQueue('reports');
  ```
- **Horizon**: Monitor and manage queue workers
- **Octane** (optional): Laravel Octane for high-performance application serving

**5. Database Connection Management**
- **Connection Pooling**: RDS Proxy for connection pooling
- **Read Replicas**: Separate read and write operations (optional)
- **Transaction Optimization**: Keep transactions short and focused

### Scalability

**Horizontal Scaling**:
- **Stateless Application**: Sessions stored in Redis, not on EC2 instances
- **Auto Scaling Group**: Scale EC2 instances based on CPU/memory metrics
- **Load Balancer**: Distribute traffic across multiple instances
- **Database Scaling**: RDS read replicas for read-heavy workloads

**Vertical Scaling**:
- **EC2 Instance Types**: Start with t3.small, upgrade to t3.medium/large as needed
- **RDS Instance Types**: Start with db.t3.micro, upgrade to db.t3.small/medium
- **ElastiCache**: Start with cache.t3.micro, upgrade as needed

**Current Capacity**:
- **Users**: 90 employees (current), can scale to 500+ with current architecture
- **Concurrent Users**: 20-30 simultaneous users without performance degradation
- **Database Size**: PostgreSQL supports terabytes of data (5+ years of IPCR data)
- **Request Throughput**: 100+ requests/second with single t3.small instance

### Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Dashboard Load Time | < 2 seconds | Time to interactive |
| Form Submission | < 3 seconds | Server response time |
| PDF Generation | < 10 seconds | End-to-end generation |
| Score Calculation | < 1 second | Database query + computation |
| API Response Time | < 500ms | 95th percentile |
| Database Query Time | < 100ms | Average query time |

### Monitoring and Alerting

**CloudWatch Metrics**:
- EC2 CPU utilization (alert > 80%)
- EC2 memory utilization (alert > 85%)
- RDS CPU utilization (alert > 75%)
- RDS storage space (alert < 20% free)
- Application error rate (alert > 1%)
- Response time (alert > 3 seconds)

**Application Performance Monitoring**:
- Laravel Telescope for local debugging
- CloudWatch Logs for production monitoring
- Custom metrics for business logic (IPCR creation rate, rating submission rate)

### Known Limitations

**AWS Service Limits**:
- **EC2**: Default limit of 20 instances per region (can request increase)
- **RDS**: Maximum storage of 64 TB per instance
- **S3**: No practical limit on storage or requests
- **ElastiCache**: Maximum 500 nodes per region

**Application Limits**:
- **PDF Generation**: Limited by server memory (max ~100 concurrent generations)
- **Concurrent Writes**: PostgreSQL handles thousands of concurrent connections
- **File Upload Size**: Configurable in Laravel (default 2MB, can increase to 100MB)

## Deployment Strategy

### Development Environment

**Local Development**:
- **Laravel Sail**: Docker-based local development environment
- **PostgreSQL**: Local database via Docker
- **Redis**: Local cache via Docker
- **Mailhog**: Local email testing
- **Laravel Telescope**: Debugging and profiling

**Development Tools**:
- **Git**: Version control with GitHub/GitLab
- **Composer**: PHP dependency management
- **NPM**: Frontend dependency management
- **Laravel Mix**: Asset compilation
- **PHPUnit**: Unit and feature testing
- **Laravel Dusk**: Browser testing

### Staging Environment

**AWS Infrastructure** (Staging):
- **EC2**: Single t3.small instance
- **RDS**: db.t3.micro PostgreSQL (single-AZ)
- **ElastiCache**: cache.t3.micro Redis
- **S3**: Separate staging bucket
- **CloudFront**: Staging distribution

**Purpose**:
- User acceptance testing (UAT)
- Integration testing
- Performance testing
- Training environment

### Production Environment

**AWS Infrastructure** (Production):
- **EC2**: Auto Scaling Group (1-3 t3.small instances)
- **Application Load Balancer**: Distribute traffic
- **RDS**: db.t3.small PostgreSQL with Multi-AZ
- **ElastiCache**: cache.t3.micro Redis with replication
- **S3**: Production bucket with versioning enabled
- **CloudFront**: Production CDN distribution
- **Route 53**: DNS management
- **ACM**: SSL/TLS certificates

**High Availability Setup** (Optional):
- Multi-AZ RDS deployment
- ElastiCache replication group
- Auto Scaling across multiple availability zones
- S3 cross-region replication

### Deployment Process

**CI/CD Pipeline** (GitHub Actions / GitLab CI):

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
      - name: Install Dependencies
        run: composer install
      - name: Run Tests
        run: php artisan test
      
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to EC2
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd /var/www/ipcr-system
            git pull origin main
            composer install --no-dev --optimize-autoloader
            php artisan migrate --force
            php artisan config:cache
            php artisan route:cache
            php artisan view:cache
            php artisan queue:restart
            sudo systemctl reload php8.2-fpm
```

**Deployment Steps**:
1. **Code Review**: Pull request review and approval
2. **Automated Testing**: Run PHPUnit tests in CI pipeline
3. **Build Assets**: Compile CSS/JS with Laravel Mix
4. **Deploy to Staging**: Automatic deployment to staging environment
5. **UAT**: User acceptance testing on staging
6. **Deploy to Production**: Manual approval, then automatic deployment
7. **Database Migration**: Run migrations with zero-downtime strategy
8. **Cache Clearing**: Clear application cache
9. **Queue Restart**: Restart queue workers
10. **Health Check**: Verify application health post-deployment

**Zero-Downtime Deployment**:
- Use Laravel Envoyer or Deployer for atomic deployments
- Symlink strategy for instant switchover
- Keep old release for quick rollback

### Infrastructure as Code

**Terraform Configuration**:
```hcl
# terraform/main.tf
resource "aws_instance" "app_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.small"
  
  tags = {
    Name = "IPCR-App-Server"
    Environment = "production"
  }
}

resource "aws_db_instance" "postgres" {
  identifier        = "ipcr-db"
  engine            = "postgres"
  engine_version    = "15.3"
  instance_class    = "db.t3.small"
  allocated_storage = 20
  
  multi_az               = true
  backup_retention_period = 7
  
  tags = {
    Name = "IPCR-Database"
    Environment = "production"
  }
}

resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "ipcr-cache"
  engine               = "redis"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 1
  parameter_group_name = "default.redis7"
  
  tags = {
    Name = "IPCR-Cache"
    Environment = "production"
  }
}
```

### Rollback Plan

**Rollback Strategies**:
1. **Application Rollback**: Revert to previous release symlink (< 1 minute)
2. **Database Rollback**: Restore from RDS snapshot (5-15 minutes)
3. **Code Rollback**: Git revert and redeploy (5-10 minutes)

**Rollback Triggers**:
- Critical bugs in production
- Database migration failures
- Performance degradation > 50%
- Error rate > 5%

### Backup Strategy

**Automated Backups**:
- **RDS Automated Backups**: Daily snapshots, 7-day retention
- **RDS Manual Snapshots**: Before major deployments
- **S3 Versioning**: Enabled for PDF storage
- **Database Exports**: Weekly PostgreSQL dumps to S3

**Backup Schedule**:
- Daily: RDS automated snapshot (3 AM UTC)
- Weekly: Manual database export to S3 (Sunday 2 AM UTC)
- Monthly: Long-term archive to S3 Glacier

**Recovery Time Objectives**:
- **RTO** (Recovery Time Objective): 1 hour
- **RPO** (Recovery Point Objective): 24 hours (daily backups)

### Cost Estimation

**Monthly AWS Costs** (Basic Setup):
- EC2 t3.small (1 instance): $15
- RDS db.t3.micro (single-AZ): $15
- ElastiCache cache.t3.micro: $12
- S3 storage (10 GB): $0.23
- Data transfer: $5
- **Total: ~$47/month**

**Monthly AWS Costs** (High Availability):
- EC2 t3.small (2 instances): $30
- Application Load Balancer: $16
- RDS db.t3.small (Multi-AZ): $60
- ElastiCache (replication): $24
- S3 storage (10 GB): $0.23
- CloudFront: $5
- Data transfer: $10
- **Total: ~$145/month**

**Cost Optimization**:
- Use AWS Free Tier for first 12 months (saves ~$30/month)
- Reserved Instances for 1-year commitment (save 30-40%)
- S3 Lifecycle policies to archive old files to Glacier
- CloudWatch Logs retention policies (7-30 days)

## Testing Strategy

### Unit Testing

**PHPUnit Configuration**:
```php
// tests/Unit/Services/IpcrServiceTest.php
class IpcrServiceTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_create_ipcr_initializes_with_draft_status()
    {
        $user = User::factory()->create();
        $period = Period::factory()->create();
        
        $service = new IpcrService();
        $record = $service->createIPCR($user->user_id, $period->period_id);
        
        $this->assertEquals('Draft', $record->status);
        $this->assertEquals($user->user_id, $record->employee_id);
        $this->assertEquals($period->period_id, $record->period_id);
    }
    
    public function test_cannot_create_duplicate_ipcr_for_same_period()
    {
        $user = User::factory()->create();
        $period = Period::factory()->create();
        
        $service = new IpcrService();
        $service->createIPCR($user->user_id, $period->period_id);
        
        $this->expectException(DuplicateRecordException::class);
        $service->createIPCR($user->user_id, $period->period_id);
    }
}
```

**Test Coverage Goals**:
- Service layer: 90%+ coverage
- Controllers: 80%+ coverage
- Models: 70%+ coverage
- Policies: 100% coverage

### Feature Testing

**Laravel Feature Tests**:
```php
// tests/Feature/IpcrWorkflowTest.php
class IpcrWorkflowTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_employee_can_create_and_finalize_commitment()
    {
        $employee = User::factory()->create();
        $period = Period::factory()->create(['status' => 'Active']);
        
        $this->actingAs($employee)
            ->post('/ipcr', [
                'period_id' => $period->period_id,
                'commitment_data' => [
                    'strategic' => [['description' => 'Test', 'indicators' => ['I1'], 'timeline' => 'Q1']],
                    'core' => [['description' => 'Test', 'indicators' => ['I1'], 'timeline' => 'Q1']],
                    'support' => [['description' => 'Test', 'indicators' => ['I1'], 'timeline' => 'Q1']],
                ],
            ])
            ->assertStatus(201);
        
        $record = IpcrRecord::where('employee_id', $employee->user_id)->first();
        
        $this->actingAs($employee)
            ->post("/ipcr/{$record->record_id}/finalize")
            ->assertStatus(200);
        
        $record->refresh();
        $this->assertEquals('PendingSupervisor', $record->status);
    }
}
```

### Integration Testing

**End-to-End Workflow Tests**:
```php
// tests/Integration/CompleteIpcrWorkflowTest.php
class CompleteIpcrWorkflowTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_complete_ipcr_workflow_from_creation_to_completion()
    {
        // Setup users
        $employee = User::factory()->create();
        $supervisor = User::factory()->create();
        $director = User::factory()->create(['department' => $employee->department]);
        
        $employee->update(['supervisor_id' => $supervisor->user_id]);
        
        // Create period
        $period = Period::factory()->create(['status' => 'Active']);
        
        // Employee creates IPCR
        $ipcrService = new IpcrService();
        $record = $ipcrService->createIPCR($employee->user_id, $period->period_id);
        
        // Employee adds commitment
        $commitmentData = [
            'strategic' => [['description' => 'Strategic goal', 'indicators' => ['I1'], 'timeline' => 'Q1']],
            'core' => [['description' => 'Core task', 'indicators' => ['I1'], 'timeline' => 'Q1']],
            'support' => [['description' => 'Support activity', 'indicators' => ['I1'], 'timeline' => 'Q1']],
        ];
        $ipcrService->updateCommitment($record->record_id, $commitmentData);
        $ipcrService->finalizeCommitment($record->record_id);
        
        // Supervisor approves
        $workflowService = new WorkflowService();
        $workflowService->approveCommitment($record->record_id, $supervisor->user_id);
        
        $record->refresh();
        $this->assertEquals('Approved', $record->status);
        $this->assertNotNull($record->rater_assignments);
        
        // Transition to review phase
        $record->update(['status' => 'InReview']);
        
        // Submit ratings
        $ratingService = new RatingService();
        $ratings = [
            'strategic' => ['s1' => 5],
            'core' => ['c1' => 4],
            'support' => ['sp1' => 5],
        ];
        
        $ratingService->submitSelfRating($record->record_id, $ratings);
        $ratingService->submitSupervisorRating($record->record_id, $ratings);
        $ratingService->submitDirectorRating($record->record_id, $ratings);
        
        // Verify final score calculation
        $record->refresh();
        $this->assertEquals('Completed', $record->status);
        $this->assertNotNull($record->final_score);
        $this->assertGreaterThan(0, $record->final_score);
    }
}
```

### Browser Testing (Laravel Dusk)

**Automated Browser Tests**:
```php
// tests/Browser/IpcrFormTest.php
class IpcrFormTest extends DuskTestCase
{
    public function test_employee_can_fill_out_ipcr_form()
    {
        $employee = User::factory()->create();
        $period = Period::factory()->create(['status' => 'Active']);
        
        $this->browse(function (Browser $browser) use ($employee) {
            $browser->loginAs($employee)
                ->visit('/ipcr/create')
                ->type('commitment_data[strategic][0][description]', 'Strategic goal')
                ->type('commitment_data[strategic][0][indicators]', 'Indicator 1')
                ->type('commitment_data[strategic][0][timeline]', 'Q1 2024')
                ->press('Add Core Target')
                ->type('commitment_data[core][0][description]', 'Core task')
                ->press('Save Draft')
                ->assertSee('Draft saved successfully');
        });
    }
}
```

### Property-Based Testing

**Using Pest PHP with Property Testing**:
```php
// tests/Property/ScoreCalculationTest.php
it('calculates final score correctly for any valid ratings', function () {
    $strategic = fake()->numberBetween(1, 5);
    $core = fake()->numberBetween(1, 5);
    $support = fake()->numberBetween(1, 5);
    
    $expectedScore = ($strategic * 0.30) + ($core * 0.40) + ($support * 0.30);
    
    $service = new RatingService();
    $actualScore = $service->calculateWeightedScore($strategic, $core, $support);
    
    expect($actualScore)->toBe(round($expectedScore, 2));
})->repeat(100);
```

### Performance Testing

**Load Testing with Apache JMeter**:
- Simulate 50 concurrent users
- Test dashboard load time
- Test form submission throughput
- Test PDF generation under load

**Database Performance Testing**:
- Query execution time benchmarks
- Index effectiveness analysis
- JSONB query performance
- Transaction throughput testing

### Security Testing

**Automated Security Scans**:
- **Laravel Security Checker**: Check for known vulnerabilities in dependencies
- **OWASP ZAP**: Automated security scanning
- **SQL Injection Testing**: Verify Eloquent ORM protection
- **XSS Testing**: Verify Blade template escaping

**Manual Security Testing**:
- Authorization bypass attempts
- CSRF token validation
- Session hijacking prevention
- File upload security

## Maintenance and Support

### Monitoring

**CloudWatch Dashboards**:
- Application metrics (request rate, error rate, response time)
- Infrastructure metrics (CPU, memory, disk, network)
- Database metrics (connections, queries, slow queries)
- Cache metrics (hit rate, evictions, memory usage)

**CloudWatch Alarms**:
```yaml
Alarms:
  - Name: HighCPUUtilization
    Metric: CPUUtilization
    Threshold: 80%
    Action: SNS notification + Auto Scaling
  
  - Name: HighErrorRate
    Metric: 5XXError
    Threshold: 1%
    Action: SNS notification to dev team
  
  - Name: SlowResponseTime
    Metric: TargetResponseTime
    Threshold: 3 seconds
    Action: SNS notification
  
  - Name: DatabaseStorageLow
    Metric: FreeStorageSpace
    Threshold: < 20%
    Action: SNS notification + increase storage
```

**Application Logging**:
- Laravel Log channels (daily, slack, cloudwatch)
- Structured logging with context
- Error tracking with stack traces
- Audit log monitoring

**Log Aggregation**:
```php
// config/logging.php
'channels' => [
    'cloudwatch' => [
        'driver' => 'monolog',
        'handler' => CloudWatchLogsHandler::class,
        'formatter' => JsonFormatter::class,
        'level' => 'info',
    ],
    
    'slack' => [
        'driver' => 'slack',
        'url' => env('LOG_SLACK_WEBHOOK_URL'),
        'level' => 'error',
    ],
],
```

### Backup Strategy

**Automated Backups**:
- **RDS Automated Snapshots**: Daily at 3 AM UTC, 7-day retention
- **RDS Manual Snapshots**: Before major deployments, 30-day retention
- **S3 Versioning**: Enabled for all PDF files
- **Database Exports**: Weekly PostgreSQL dumps to S3 (Sunday 2 AM UTC)
- **Application Code**: Git repository with tags for releases

**Backup Verification**:
- Monthly restore testing to staging environment
- Automated backup integrity checks
- Backup size monitoring

**Disaster Recovery Plan**:
1. **Database Failure**: Restore from latest RDS snapshot (15-30 minutes)
2. **Application Failure**: Redeploy from Git tag (5-10 minutes)
3. **S3 Data Loss**: Restore from versioned objects (immediate)
4. **Complete AWS Region Failure**: Restore to different region (1-2 hours)

### Support Process

**Support Tiers**:

**Tier 1 - User Support**:
- Handled by designated admin user
- Common issues: password reset, access requests, form help
- Response time: 4 business hours
- Resolution time: 1 business day

**Tier 2 - Technical Support**:
- Handled by IT staff
- Issues: system errors, performance problems, data issues
- Response time: 2 business hours
- Resolution time: 1-2 business days

**Tier 3 - Development Support**:
- Handled by development team
- Issues: bugs, feature requests, system modifications
- Response time: 1 business day
- Resolution time: 1-2 weeks (depending on complexity)

**Support Channels**:
- Email: ipcr-support@pshs.edu.ph
- Help Desk: Internal ticketing system
- Documentation: Wiki with FAQs and guides

### Maintenance Windows

**Scheduled Maintenance**:
- **Weekly**: Sunday 2-4 AM UTC (database optimization, cache clearing)
- **Monthly**: First Sunday 2-6 AM UTC (system updates, security patches)
- **Quarterly**: Major feature releases and infrastructure updates

**Maintenance Notifications**:
- Email notification 7 days before scheduled maintenance
- In-app banner 24 hours before maintenance
- Status page updates during maintenance

### Update Process

**Security Updates**:
- Critical security patches: Within 24 hours
- High-priority patches: Within 1 week
- Regular updates: Monthly maintenance window

**Feature Updates**:
- Minor features: Bi-weekly releases
- Major features: Quarterly releases
- Breaking changes: Annual releases with migration guide

**Database Schema Updates**:
- Laravel migrations for version control
- Backward-compatible changes preferred
- Zero-downtime migrations when possible
- Rollback plan for every migration

## Future Enhancements

### Phase 2 Features

**1. Email Notifications** (Amazon SES)
- Commitment approval/rejection notifications
- Rating deadline reminders
- Workflow status updates
- Weekly digest for pending actions

**Implementation**:
```php
// app/Notifications/CommitmentApproved.php
class CommitmentApproved extends Notification
{
    public function via($notifiable)
    {
        return ['mail', 'database'];
    }
    
    public function toMail($notifiable)
    {
        return (new MailMessage)
            ->subject('IPCR Commitment Approved')
            ->line('Your performance commitment has been approved.')
            ->action('View IPCR', url('/ipcr/' . $this->record->record_id))
            ->line('You can now proceed with the review phase.');
    }
}
```

**2. Advanced Reporting and Analytics**
- Department-wide performance dashboards
- Trend analysis across evaluation periods
- Export to Excel with charts
- Custom report builder

**3. Mobile Application**
- React Native mobile app for iOS and Android
- Push notifications for workflow events
- Offline mode for viewing IPCRs
- Mobile-optimized rating submission

**4. Integration with HR Systems**
- Employee data synchronization
- Organizational structure import
- Performance data export to HRIS
- Single sign-on (SSO) integration

**5. Multi-Year Trend Analysis**
- Historical performance tracking
- Year-over-year comparisons
- Career progression visualization
- Predictive analytics for performance trends

**6. Enhanced PDF Reports**
- Customizable PDF templates
- Digital signatures for approvals
- Watermarking for official documents
- Batch PDF generation for departments

**7. Collaborative Features**
- Comments on performance targets
- Real-time collaboration on commitments
- Supervisor feedback during commitment phase
- Peer review functionality

### Technical Debt and Improvements

**1. Microservices Architecture** (if user base grows significantly)
- Separate services for authentication, IPCR management, reporting
- API Gateway for service orchestration
- Event-driven architecture with SQS/SNS

**2. GraphQL API**
- Replace REST API with GraphQL for flexible queries
- Reduce over-fetching and under-fetching
- Real-time subscriptions for live updates

**3. Advanced Caching**
- Redis Cluster for high availability
- Cache warming strategies
- Distributed caching across regions

**4. Machine Learning Integration**
- Performance prediction models
- Anomaly detection in ratings
- Automated performance insights
- Natural language processing for commitment analysis

**5. Blockchain for Audit Trail** (optional)
- Immutable audit logs on blockchain
- Cryptographic proof of record integrity
- Tamper-proof performance records

### Infrastructure Improvements

**1. Multi-Region Deployment**
- Active-active deployment across AWS regions
- Global load balancing with Route 53
- Cross-region database replication
- Disaster recovery with automatic failover

**2. Kubernetes Migration**
- Containerize application with Docker
- Deploy to Amazon EKS (Elastic Kubernetes Service)
- Auto-scaling based on custom metrics
- Blue-green deployments

**3. Serverless Components**
- AWS Lambda for PDF generation
- Lambda for scheduled tasks (reminders, reports)
- API Gateway for serverless API endpoints
- Reduce infrastructure costs

**4. Enhanced Security**
- AWS WAF for DDoS protection
- AWS Shield for advanced threat protection
- AWS GuardDuty for threat detection
- Penetration testing and security audits

### Cost Optimization Strategies

**1. Reserved Instances**
- 1-year or 3-year commitment for EC2 and RDS
- Save 30-60% on compute costs

**2. Spot Instances**
- Use spot instances for non-critical workloads
- Queue workers on spot instances (save 70-90%)

**3. S3 Lifecycle Policies**
- Move old PDFs to S3 Glacier after 2 years
- Delete temporary files after 30 days
- Reduce storage costs by 80%

**4. CloudFront Optimization**
- Optimize cache hit ratio
- Compress assets with Brotli
- Reduce data transfer costs

**5. Database Optimization**
- Right-size RDS instances based on actual usage
- Use Aurora Serverless for variable workloads
- Implement read replicas only when needed

## Glossary

- **IPCR**: Individual Performance Commitment and Review
- **PSHS-ZRC**: Philippine Science High School – Zamboanga Regional Campus
- **Strategic Function**: High-level organizational goals and initiatives (30% weight)
- **Core Function**: Primary job responsibilities and duties (40% weight)
- **Support Function**: Administrative and support activities (30% weight)
- **Rater**: User assigned to evaluate an employee's performance
- **Commitment Phase**: Period when employees set performance targets
- **Review Phase**: Period when raters evaluate employee performance
- **Laravel**: PHP web application framework (version 11.x)
- **Eloquent ORM**: Laravel's object-relational mapper for database interactions
- **Blade**: Laravel's templating engine for views
- **Alpine.js**: Lightweight JavaScript framework for interactivity
- **Tailwind CSS**: Utility-first CSS framework
- **PostgreSQL**: Open-source relational database (version 15+)
- **JSONB**: PostgreSQL's binary JSON data type for flexible storage
- **Redis**: In-memory data store for caching and sessions
- **S3**: Amazon Simple Storage Service for file storage
- **CloudFront**: Amazon's content delivery network (CDN)
- **RDS**: Amazon Relational Database Service
- **ElastiCache**: Amazon's managed Redis/Memcached service
- **EC2**: Amazon Elastic Compute Cloud (virtual servers)
- **CloudWatch**: AWS monitoring and logging service
- **IAM**: AWS Identity and Access Management
- **VPC**: Virtual Private Cloud (isolated network)
- **Auto Scaling**: Automatic adjustment of compute capacity
- **Load Balancer**: Distributes traffic across multiple servers
- **Multi-AZ**: Multi-Availability Zone deployment for high availability
- **Terraform**: Infrastructure as Code tool for AWS provisioning
- **CI/CD**: Continuous Integration/Continuous Deployment
- **PHPUnit**: PHP testing framework
- **Laravel Dusk**: Browser automation and testing
- **Pest**: Modern PHP testing framework
- **Composer**: PHP dependency manager
- **NPM**: Node Package Manager for JavaScript dependencies
- **Laravel Mix**: Asset compilation tool
- **Laravel Sail**: Docker-based local development environment
- **Laravel Telescope**: Debugging and profiling tool
- **Laravel Horizon**: Queue monitoring dashboard
- **Laravel Sanctum**: API authentication system
- **Laravel Socialite**: OAuth authentication library
- **CSRF**: Cross-Site Request Forgery protection
- **XSS**: Cross-Site Scripting prevention
- **SQL Injection**: Database attack prevention
- **RBAC**: Role-Based Access Control
- **ACID**: Atomicity, Consistency, Isolation, Durability (database properties)
- **ORM**: Object-Relational Mapping
- **API**: Application Programming Interface
- **REST**: Representational State Transfer
- **HTTPS**: Hypertext Transfer Protocol Secure
- **TLS**: Transport Layer Security
- **SSL**: Secure Sockets Layer
- **OAuth 2.0**: Open Authorization standard
- **JWT**: JSON Web Token
- **SPA**: Single Page Application
- **MVC**: Model-View-Controller architecture pattern
- **DTO**: Data Transfer Object
- **Repository Pattern**: Data access abstraction pattern
- **Service Layer**: Business logic encapsulation pattern
- **Dependency Injection**: Design pattern for loose coupling
- **Eager Loading**: Loading related data to prevent N+1 queries
- **Lazy Loading**: Loading data only when needed
- **Query Builder**: Fluent interface for building database queries
- **Migration**: Database schema version control
- **Seeder**: Database data population for testing
- **Factory**: Test data generation pattern
- **Middleware**: Request/response filtering layer
- **Policy**: Authorization logic encapsulation
- **Gate**: Simple closure-based authorization
- **Event**: Application occurrence that can trigger listeners
- **Listener**: Code that responds to events
- **Job**: Queued task for background processing
- **Queue**: Background job processing system
- **Scheduler**: Cron-like task scheduling
- **Artisan**: Laravel's command-line interface
- **Tinker**: Laravel's REPL (Read-Eval-Print Loop)
- **Facade**: Static interface to classes in service container
- **Service Container**: Dependency injection container
- **Service Provider**: Bootstrap application services
- **Trait**: Code reuse mechanism in PHP
- **Namespace**: Code organization mechanism
- **PSR**: PHP Standards Recommendation
- **Autoloading**: Automatic class loading
- **Opcode Cache**: PHP bytecode caching
- **Session**: User state management
- **Cookie**: Client-side data storage
- **Flash Data**: Temporary session data
- **Validation**: Input data verification
- **Sanitization**: Input data cleaning
- **Pagination**: Splitting data into pages
- **Throttling**: Rate limiting for requests
- **CORS**: Cross-Origin Resource Sharing
- **CDN**: Content Delivery Network
- **Edge Location**: CDN server location
- **Origin**: Source server for CDN content
- **Cache Hit**: Successful cache retrieval
- **Cache Miss**: Failed cache retrieval requiring database query
- **TTL**: Time To Live (cache expiration)
- **Eviction**: Removal of cached data
- **Snapshot**: Point-in-time database backup
- **Replication**: Database data copying for redundancy
- **Failover**: Automatic switch to backup system
- **Rollback**: Reverting to previous version
- **Blue-Green Deployment**: Zero-downtime deployment strategy
- **Canary Deployment**: Gradual rollout to subset of users
- **Feature Flag**: Toggle for enabling/disabling features
- **A/B Testing**: Comparing two versions to determine better performance
- **Load Testing**: Testing system under expected load
- **Stress Testing**: Testing system beyond normal capacity
- **Penetration Testing**: Security testing by simulating attacks
- **UAT**: User Acceptance Testing
- **RTO**: Recovery Time Objective
- **RPO**: Recovery Point Objective
- **SLA**: Service Level Agreement
- **SLO**: Service Level Objective
- **SLI**: Service Level Indicator


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Role-Based Data Retrieval

*For any* authenticated user, retrieving the user's roles from the PostgreSQL database SHALL return the exact roles assigned to that user in the users and user_roles tables.

**Validates: Requirements 1.2**

### Property 2: Permission Verification

*For any* user, resource, and required permission combination, the permission check SHALL return true if and only if the user's roles grant that permission.

**Validates: Requirements 1.3**

### Property 3: Employee Record Access Control

*For any* Employee and IPCR_Record, the Employee SHALL have access to the record if and only if the record's employeeId matches the Employee's userId.

**Validates: Requirements 1.4**

### Property 4: Supervisor Record Access Control

*For any* Supervisor and IPCR_Record, the Supervisor SHALL have access to the record if and only if the record's employeeId matches a direct report's userId in the organizational hierarchy.

**Validates: Requirements 1.5**

### Property 5: Rater Record Access Control

*For any* Rater and IPCR_Record, the Rater SHALL have access to the record if and only if the Rater's userId appears in the record's raterAssignments.

**Validates: Requirements 1.6**

### Property 6: Director Record Access Control

*For any* Director and IPCR_Record, the Director SHALL have access to the record if and only if the record's employee belongs to the Director's department.

**Validates: Requirements 1.7**

### Property 7: Admin Universal Access

*For any* user with Admin role and any IPCR_Record, the Admin SHALL have access to the record.

**Validates: Requirements 1.8**

### Property 8: Record Initialization

*For any* Employee and Evaluation_Period, creating a new IPCR_Record SHALL initialize the record with status "Draft" and the correct employeeId and periodId.

**Validates: Requirements 2.1**

### Property 9: Unique Record Per Period

*For any* Employee and Evaluation_Period, attempting to create a second active IPCR_Record SHALL be rejected by the system.

**Validates: Requirements 2.2**

### Property 10: Draft Editability

*For any* IPCR_Record with status "Draft", the owning Employee SHALL be able to modify the commitment data.

**Validates: Requirements 2.3**

### Property 11: Non-Draft Immutability

*For any* IPCR_Record with status other than "Draft", attempting to edit commitment data SHALL be rejected by the system.

**Validates: Requirements 2.7**

### Property 12: Performance Target Validation

*For any* performance target submission, the system SHALL reject targets that lack description, success indicators, or timeline.

**Validates: Requirements 2.4**

### Property 13: Three-Function Completeness

*For any* commitment finalization attempt, the system SHALL reject commitments that do not contain at least one target in each of the three functions (Strategic, Core, Support).

**Validates: Requirements 2.5**

### Property 14: Commitment Finalization Transition

*For any* valid commitment finalization, the IPCR_Record status SHALL transition from "Draft" to "PendingSupervisor".

**Validates: Requirements 2.6**

### Property 15: Timestamp Recording

*For any* save operation on an IPCR_Record, the updated_at timestamp SHALL be updated to the current time automatically by PostgreSQL.

**Validates: Requirements 2.8**

### Property 16: Supervisor Review Queue Filtering

*For any* Supervisor, the review queue SHALL contain exactly those IPCR_Records with status "PendingSupervisor" where the employeeId is a direct report of that Supervisor.

**Validates: Requirements 3.1**

### Property 17: Approval Status Transition

*For any* commitment approval by a Supervisor, the IPCR_Record status SHALL transition to "Approved".

**Validates: Requirements 3.2**

### Property 18: Rater Assignment on Approval

*For any* commitment approval, the system SHALL assign raters including the direct Supervisor, appropriate Committee_Chair (if applicable), and appropriate Director based on organizational structure.

**Validates: Requirements 3.3, 4.1, 4.2, 4.3**

### Property 19: Rejection Status Transition

*For any* commitment rejection by a Supervisor, the IPCR_Record status SHALL transition to "Rejected".

**Validates: Requirements 3.4**

### Property 20: Rejection Reason Requirement

*For any* commitment rejection attempt without a rejection reason, the system SHALL reject the operation.

**Validates: Requirements 3.5**

### Property 21: Rejected Record Editability

*For any* IPCR_Record with status "Rejected", the owning Employee SHALL be able to edit and resubmit the commitment.

**Validates: Requirements 3.6**

### Property 22: Rater Assignment Persistence

*For any* rater assignment operation, the assigned rater userIds SHALL be stored in the IPCR_Record's rater_assignments JSONB field in the PostgreSQL database.

**Validates: Requirements 4.4**

### Property 23: Rater Submission Authorization

*For any* rating submission attempt, the system SHALL allow the submission if and only if the submitter's userId is in the record's raterAssignments.

**Validates: Requirements 4.5**

### Property 24: Review Phase Status Transition

*For any* IPCR_Record with status "Approved" when the Review_Phase begins, the status SHALL transition to "InReview".

**Validates: Requirements 5.1**

### Property 25: Rating Data Persistence

*For any* rating submission (self, supervisor, committee, or director), the rating data SHALL be saved to the corresponding JSONB field (self_rating, supervisor_rating, committee_rating, director_rating) in the ipcr_records table.

**Validates: Requirements 5.2, 5.3, 5.4, 5.5**

### Property 26: Rating Value Range Validation

*For any* rating submission, the system SHALL reject ratings where any value is not an integer between 1 and 5 inclusive.

**Validates: Requirements 5.6, 10.2**

### Property 27: Rating Completeness Validation

*For any* rating submission, the system SHALL reject submissions that do not include ratings for all performance targets across all three functions.

**Validates: Requirements 5.7**

### Property 28: Pre-Deadline Rating Editability

*For any* submitted rating before the review deadline, the Rater SHALL be able to edit and resubmit the rating.

**Validates: Requirements 5.9**

### Property 29: Score Calculation Trigger

*For any* IPCR_Record where all assigned Raters have submitted ratings, the system SHALL calculate the Final_Score.

**Validates: Requirements 6.1**

### Property 30: Weighted Score Calculation

*For any* IPCR_Record with complete ratings, the Final_Score SHALL equal (Strategic_Average × 0.30) + (Core_Average × 0.40) + (Support_Average × 0.30), where each average is computed from all Rater ratings for that function, rounded to two decimal places.

**Validates: Requirements 6.2, 6.3, 6.4, 6.5, 6.8**

### Property 31: Score Persistence

*For any* Final_Score calculation, the score SHALL be stored in the ipcr_records table's final_score column as a DECIMAL(5,2) value.

**Validates: Requirements 6.6**

### Property 32: Completion Status Transition

*For any* Final_Score calculation, the IPCR_Record status SHALL transition to "Completed".

**Validates: Requirements 6.7**

### Property 33: Evaluation Period Required Fields

*For any* Evaluation_Period creation attempt, the system SHALL reject periods that lack period name, start date, end date, commitment deadline, or review deadline.

**Validates: Requirements 7.1**

### Property 34: Period Date Ordering Validation

*For any* Evaluation_Period creation attempt, the system SHALL reject periods where commitment deadline is not before review deadline, or where start date is not before end date.

**Validates: Requirements 7.2, 7.3**

### Property 35: Period Initial Status

*For any* Evaluation_Period creation, the period SHALL be initialized with status "Active".

**Validates: Requirements 7.4**

### Property 36: Period Closure Status Transition

*For any* Evaluation_Period closure, the period status SHALL transition to "Closed".

**Validates: Requirements 7.5**

### Property 37: Closed Period Record Prevention

*For any* Evaluation_Period with status "Closed", attempting to create a new IPCR_Record for that period SHALL be rejected.

**Validates: Requirements 7.6**

### Property 38: Single Active Period

*For any* attempt to create or activate an Evaluation_Period when another period has status "Active", the system SHALL reject the operation.

**Validates: Requirements 7.7**

### Property 39: User Account Required Fields

*For any* user account creation attempt, the system SHALL reject accounts that lack userId, name, position, department, or supervisorId.

**Validates: Requirements 8.1**

### Property 40: Role Existence Validation

*For any* role assignment attempt, the system SHALL reject assignments where any role does not exist in the roles table.

**Validates: Requirements 8.2**

### Property 41: Supervisor Update Persistence

*For any* supervisor update operation, the new supervisorId SHALL be stored in the user's record in the PostgreSQL users table.

**Validates: Requirements 8.3**

### Property 42: Account Deactivation Flag

*For any* user account deactivation, the is_active flag SHALL be set to false in the user's record in the users table.

**Validates: Requirements 8.4**

### Property 43: Deactivated Account Access Prevention

*For any* login attempt by a user with is_active flag set to false, the system SHALL reject the login.

**Validates: Requirements 8.5**

### Property 44: Comprehensive Audit Logging

*For any* critical operation (record creation, record update, commitment approval/rejection, rating submission, user data modification, period creation/closure), the system SHALL create an audit log entry in the audit_logs table containing timestamp, user_id, action type, affected record_id, operation details (JSONB), IP address, and user agent.

**Validates: Requirements 3.7, 5.8, 8.6, 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.7**

### Property 45: Audit Log Query Filtering

*For any* audit log query with filters (date range, user, action type), the system SHALL return only entries matching all specified filters.

**Validates: Requirements 9.8**

### Property 46: Required Field Validation

*For any* form submission, the system SHALL reject submissions where any required field is missing or empty.

**Validates: Requirements 10.1**

### Property 47: Date Format Validation

*For any* date submission, the system SHALL reject dates that do not conform to the expected date format.

**Validates: Requirements 10.3**

### Property 48: Validation Error Messaging

*For any* validation failure, the system SHALL display a descriptive error message to the user.

**Validates: Requirements 10.4**

### Property 49: Validation Prevents Persistence

*For any* validation failure, the system SHALL prevent the invalid data from being saved to the PostgreSQL database.

**Validates: Requirements 10.5**

### Property 50: Input Sanitization

*For any* data save operation, the system SHALL sanitize all user inputs to remove or escape potentially malicious content before storage.

**Validates: Requirements 10.6**

### Property 51: Invalid Workflow Transition Rejection

*For any* workflow state transition attempt that is not valid according to the workflow state machine, the system SHALL reject the operation and display an error message.

**Validates: Requirements 10.7**

### Property 52: Completed Record PDF Generation

*For any* IPCR_Record with status "Completed", the owning Employee SHALL be able to generate a PDF report.

**Validates: Requirements 11.1**

### Property 53: PDF Content Completeness

*For any* PDF report generation, the generated document SHALL include employee information, commitment data, all submitted ratings, and the Final_Score.

**Validates: Requirements 11.2**

### Property 54: PDF URL Persistence

*For any* PDF report generation, the system SHALL store the S3 PDF URL in the ipcr_records table's pdf_url column.

**Validates: Requirements 11.4**

### Property 55: PDF URL Retrieval

*For any* PDF report request where a PDF URL exists in the ipcr_records table, the system SHALL retrieve and return that S3 URL with appropriate signed URL for secure access.

**Validates: Requirements 11.5**

### Property 56: Authorized PDF Generation

*For any* Supervisor or Admin with access to an IPCR_Record, they SHALL be able to generate a PDF report for that record.

**Validates: Requirements 11.6**

### Property 57: Dashboard Content

*For any* user accessing the dashboard, the system SHALL display that user's pending actions and recent IPCR_Records according to their role and access permissions.

**Validates: Requirements 12.1**

### Property 58: Error Message Clarity

*For any* operation failure, the system SHALL provide a clear and descriptive error message.

**Validates: Requirements 12.7**

### Property 59: Batch Operations Usage

*For any* PostgreSQL database access operation involving multiple rows, the system SHALL use Eloquent's batch operations (chunk, cursor) or bulk inserts rather than individual N+1 queries.

**Validates: Requirements 13.6**

### Property 60: Backup Export Completeness

*For any* manual backup request, the system SHALL export all database tables to SQL dump format using PostgreSQL's pg_dump utility.

**Validates: Requirements 14.2**

### Property 61: Backup Storage Location

*For any* manual backup operation, the system SHALL store the backup files in the designated S3 bucket with appropriate lifecycle policies.

**Validates: Requirements 14.3**

### Property 62: Function Weights Storage

*For any* function weight configuration, the weights SHALL be stored in the functions table and retrievable via Eloquent ORM for score calculations with Redis caching.

**Validates: Requirements 15.1**

### Property 63: Weight Sum Validation

*For any* function weight update attempt, the system SHALL reject updates where the sum of Strategic, Core, and Support weights does not equal 100%.

**Validates: Requirements 15.2**

### Property 64: Future Weight Application

*For any* function weight update, subsequent score calculations SHALL use the new weights.

**Validates: Requirements 15.3**

### Property 65: Historical Score Preservation

*For any* function weight update, existing Final_Scores in completed IPCR_Records SHALL remain unchanged.

**Validates: Requirements 15.4**

### Property 66: Rating Scale Configuration

*For any* rating scale definition, the system SHALL store the scale configuration and allow its use in validations.

**Validates: Requirements 15.5**

### Property 67: Rating Scale Bounds Validation

*For any* rating scale update attempt, the system SHALL reject updates that do not define both minimum and maximum values.

**Validates: Requirements 15.6**
