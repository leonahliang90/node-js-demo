# Document Archiver Database Design

## Overview
This database design supports the Document Archiver system with git-like versioning, full-text search capabilities, webhook event tracking, and time-based retention policies.

## Entity Relationship Diagram

```mermaid
erDiagram
    DOCUMENTS ||--o{ VERSIONS : "has"
    DOCUMENTS ||--o{ TAGS : "has"
    DOCUMENTS ||--o{ SEARCH_INDEX : "indexed in"
    DOCUMENTS }o--|| SOURCE_SYSTEMS : "from"

    VERSIONS ||--o| VERSIONS : "parent of"
    VERSIONS }o--|| BRANCHES : "belongs to"
    VERSIONS ||--o{ VERSION_FILES : "contains"
    VERSIONS ||--o{ VERSION_CHANGES : "tracks"

    BRANCHES ||--o{ COMMITS : "has"
    BRANCHES }o--|| DOCUMENTS : "belongs to"

    WEBHOOK_EVENTS ||--o| DOCUMENTS : "creates"
    WEBHOOK_EVENTS ||--o| ARCHIVE_JOBS : "triggers"

    ARCHIVE_JOBS ||--o| DOCUMENTS : "archives"
    ARCHIVE_JOBS ||--o| VERSIONS : "creates"

    RETENTION_POLICIES ||--o{ DOCUMENTS : "applies to"

    AUDIT_LOGS ||--o| DOCUMENTS : "tracks"
    AUDIT_LOGS ||--o| USERS : "performed by"

    USERS ||--o{ AUDIT_LOGS : "performs"
    USERS ||--o{ API_KEYS : "owns"

    DOCUMENTS {
        uuid id PK
        string document_id UK "external document ID"
        string name
        uuid source_system_id FK
        string content_type
        bigint size_bytes
        string current_branch
        string current_version
        string current_commit_hash
        timestamp created_at
        timestamp archived_at
        timestamp retention_until
        timestamp deleted_at
        boolean is_deleted
        jsonb metadata
        int total_versions
    }

    VERSIONS {
        uuid id PK
        uuid document_id FK
        string commit_hash UK "SHA-256 hash"
        string version_number "v1, v2, etc"
        string parent_commit_hash FK
        uuid branch_id FK
        string s3_bucket
        string s3_key
        string s3_version_id
        bigint compressed_size
        bigint original_size
        float compression_ratio
        string compression_format "zip"
        string commit_message
        string author
        timestamp created_at
        jsonb metadata
        jsonb file_checksums
    }

    BRANCHES {
        uuid id PK
        uuid document_id FK
        string branch_name UK "main, archive, historical"
        string head_commit_hash FK
        string description
        boolean is_default
        boolean is_protected
        timestamp created_at
        timestamp updated_at
        string created_by
    }

    COMMITS {
        uuid id PK
        string commit_hash UK
        uuid branch_id FK
        uuid version_id FK
        string parent_commit_hash
        string commit_message
        string author
        timestamp commit_date
        jsonb metadata
    }

    VERSION_FILES {
        uuid id PK
        uuid version_id FK
        string file_name
        string file_path
        string content_type
        bigint file_size
        string checksum_md5
        string checksum_sha256
        timestamp created_at
    }

    VERSION_CHANGES {
        uuid id PK
        uuid version_id FK
        string change_type "added, modified, deleted"
        string file_path
        bigint size_delta
        jsonb diff_summary
        timestamp created_at
    }

    TAGS {
        uuid id PK
        uuid document_id FK
        string tag_name
        string tag_value
        string tag_type "system, custom, metadata"
        timestamp created_at
    }

    SEARCH_INDEX {
        uuid id PK
        uuid document_id FK
        uuid version_id FK
        text content_text
        tsvector search_vector
        string language "en"
        jsonb indexed_metadata
        timestamp indexed_at
        timestamp updated_at
    }

    WEBHOOK_EVENTS {
        uuid id PK
        string event_id UK
        uuid source_system_id FK
        string event_type "archive_document"
        jsonb payload
        string signature
        boolean is_verified
        string status "pending, processing, completed, failed"
        string error_message
        int retry_count
        timestamp received_at
        timestamp processed_at
        timestamp created_at
    }

    ARCHIVE_JOBS {
        uuid id PK
        string job_id UK
        uuid webhook_event_id FK
        uuid document_id FK
        string status "queued, processing, completed, failed"
        string stage "fetch, compress, upload, index"
        int progress_percent
        text error_message
        jsonb job_metadata
        timestamp started_at
        timestamp completed_at
        timestamp created_at
        int retry_count
    }

    SOURCE_SYSTEMS {
        uuid id PK
        string system_name UK
        string system_code UK
        string description
        string webhook_secret
        string api_endpoint
        jsonb auth_config
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    RETENTION_POLICIES {
        uuid id PK
        string policy_name UK
        text description
        int retention_days
        boolean auto_delete
        int grace_period_days
        string applies_to_tag
        string applies_to_source
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        uuid document_id FK
        string action "create, update, delete, download, search"
        string resource_type "document, version, branch"
        uuid resource_id
        jsonb changes
        string ip_address
        string user_agent
        timestamp created_at
    }

    USERS {
        uuid id PK
        string username UK
        string email UK
        string password_hash
        string role "admin, user, system"
        boolean is_active
        timestamp last_login
        timestamp created_at
        timestamp updated_at
    }

    API_KEYS {
        uuid id PK
        uuid user_id FK
        string key_name
        string api_key_hash UK
        string key_prefix "visible part"
        string[] permissions
        timestamp expires_at
        timestamp last_used_at
        timestamp created_at
        boolean is_active
    }

    CLEANUP_JOBS {
        uuid id PK
        string job_type "retention_cleanup, orphan_cleanup"
        string status "running, completed, failed"
        int documents_processed
        int documents_deleted
        int storage_freed_bytes
        text error_message
        timestamp started_at
        timestamp completed_at
        jsonb job_details
    }

    S3_METADATA {
        uuid id PK
        uuid version_id FK
        string s3_bucket
        string s3_key UK
        string s3_version_id
        string etag
        bigint size_bytes
        string storage_class "STANDARD, GLACIER"
        jsonb s3_metadata
        timestamp uploaded_at
        timestamp last_accessed
    }

    SEARCH_QUERIES {
        uuid id PK
        uuid user_id FK
        string query_text
        jsonb query_filters
        int results_count
        int response_time_ms
        timestamp created_at
    }
```

## Table Descriptions

### Core Document Management

#### DOCUMENTS
Primary table storing document metadata and current state.
- **document_id**: External identifier from source system
- **current_branch**: Active branch (usually "main")
- **current_version**: Latest version number
- **current_commit_hash**: HEAD commit reference
- **retention_until**: Calculated deletion date based on retention policy
- **is_deleted**: Soft delete flag
- **metadata**: Flexible JSON for custom attributes

#### VERSIONS
Git-like version/commit records for each document snapshot.
- **commit_hash**: SHA-256 hash uniquely identifying this version (git-style)
- **parent_commit_hash**: Links to previous version (creates version history tree)
- **s3_key**: Path to archive in S3 (date-based: YYYY/MM/DD/)
- **s3_version_id**: S3 object versioning ID
- **compression_ratio**: Efficiency metric (original_size / compressed_size)
- **file_checksums**: MD5/SHA256 hashes for integrity verification

#### BRANCHES
Git-like branch management for documents.
- **branch_name**: main, archive, historical, etc.
- **head_commit_hash**: Points to latest commit on this branch
- **is_default**: Primary branch flag
- **is_protected**: Prevents deletion/force updates

#### COMMITS
Detailed commit information (enriched version metadata).
- **commit_hash**: Links to VERSIONS table
- **commit_message**: Description of changes
- **author**: Source system or user who created commit

### Version Tracking

#### VERSION_FILES
Individual files within each archived version.
- **file_path**: Path within the archive
- **checksum_md5/sha256**: File integrity checksums
- **Supports**: Multi-file archives

#### VERSION_CHANGES
Diff tracking between versions.
- **change_type**: added, modified, deleted
- **size_delta**: Change in file size (+/-)
- **diff_summary**: High-level change description

### Search & Discovery

#### SEARCH_INDEX
Full-text search index for document contents.
- **content_text**: Extracted text from documents
- **search_vector**: PostgreSQL tsvector for full-text search
- **language**: Language code for search optimization
- **indexed_metadata**: Searchable metadata fields

#### TAGS
Flexible tagging system for organization.
- **tag_type**: system (auto-generated), custom (user-defined), metadata
- **Multiple tags per document**: Supports complex categorization

### Event Processing

#### WEBHOOK_EVENTS
Incoming webhook requests from source systems.
- **event_id**: Unique identifier from source system
- **payload**: Complete webhook payload (JSON)
- **signature**: HMAC signature for verification
- **is_verified**: Authentication result
- **status**: Processing state
- **retry_count**: Failed attempt tracking

#### ARCHIVE_JOBS
Background job tracking for document processing.
- **stage**: Current processing step (fetch, compress, upload, index)
- **progress_percent**: Job progress (0-100)
- **retry_count**: Retry attempt tracking
- **Async processing**: Enables long-running operations

### Configuration & Security

#### SOURCE_SYSTEMS
External systems that send documents for archiving.
- **webhook_secret**: HMAC key for signature verification
- **api_endpoint**: URL to fetch documents
- **auth_config**: API authentication details (JSON)

#### RETENTION_POLICIES
Time-based retention rules.
- **retention_days**: How long to keep documents
- **grace_period_days**: Soft delete period before permanent deletion
- **applies_to_tag/source**: Conditional policy application

#### USERS
System users and administrators.
- **role**: admin (full access), user (read-only), system (automation)

#### API_KEYS
Authentication tokens for API access.
- **key_prefix**: First 8 chars (visible for identification)
- **api_key_hash**: Hashed key for security
- **permissions**: Granular access control

### Monitoring & Compliance

#### AUDIT_LOGS
Complete audit trail of system actions.
- **action**: create, update, delete, download, search
- **resource_type/id**: What was accessed
- **changes**: JSON diff of modifications
- **ip_address/user_agent**: Security tracking

#### CLEANUP_JOBS
Retention policy cleanup job history.
- **documents_deleted**: Count of removed documents
- **storage_freed_bytes**: Space reclaimed
- **job_details**: Detailed execution log

#### S3_METADATA
S3 object metadata cache.
- **storage_class**: STANDARD, GLACIER (for tiered storage)
- **last_accessed**: For access pattern analysis
- **etag**: S3 object version identifier

#### SEARCH_QUERIES
Search analytics and performance tracking.
- **query_filters**: Applied filters (date range, tags, etc.)
- **response_time_ms**: Performance metric

## Key Relationships

### Version History Tree
```
DOCUMENTS
  └─> current_commit_hash
        └─> VERSIONS (commit_hash)
              └─> parent_commit_hash
                    └─> VERSIONS (parent)
```

### Branch Structure
```
DOCUMENTS
  └─> BRANCHES (multiple)
        ├─> main (is_default: true)
        ├─> archive
        └─> historical
            └─> COMMITS (per branch)
```

### Event Processing Flow
```
WEBHOOK_EVENTS
  └─> triggers ARCHIVE_JOBS
        └─> creates DOCUMENTS
              └─> creates VERSIONS
                    └─> updates SEARCH_INDEX
```

## Database Schema (PostgreSQL)

### Core Tables

```sql
-- Documents table
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(500) NOT NULL,
    source_system_id UUID REFERENCES source_systems(id),
    content_type VARCHAR(100),
    size_bytes BIGINT,
    current_branch VARCHAR(100) DEFAULT 'main',
    current_version VARCHAR(50),
    current_commit_hash VARCHAR(64),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    archived_at TIMESTAMP,
    retention_until TIMESTAMP,
    deleted_at TIMESTAMP,
    is_deleted BOOLEAN DEFAULT FALSE,
    metadata JSONB,
    total_versions INT DEFAULT 0,

    INDEX idx_document_id (document_id),
    INDEX idx_source_system (source_system_id),
    INDEX idx_retention (retention_until) WHERE is_deleted = FALSE,
    INDEX idx_created_at (created_at)
);

-- Versions table
CREATE TABLE versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    commit_hash VARCHAR(64) UNIQUE NOT NULL,
    version_number VARCHAR(50) NOT NULL,
    parent_commit_hash VARCHAR(64),
    branch_id UUID REFERENCES branches(id),
    s3_bucket VARCHAR(255) NOT NULL,
    s3_key VARCHAR(1000) NOT NULL,
    s3_version_id VARCHAR(255),
    compressed_size BIGINT,
    original_size BIGINT,
    compression_ratio FLOAT,
    compression_format VARCHAR(20) DEFAULT 'zip',
    commit_message TEXT,
    author VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB,
    file_checksums JSONB,

    INDEX idx_document (document_id),
    INDEX idx_commit_hash (commit_hash),
    INDEX idx_parent (parent_commit_hash),
    INDEX idx_branch (branch_id),
    UNIQUE (document_id, version_number)
);

-- Branches table
CREATE TABLE branches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    branch_name VARCHAR(100) NOT NULL,
    head_commit_hash VARCHAR(64),
    description TEXT,
    is_default BOOLEAN DEFAULT FALSE,
    is_protected BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(255),

    UNIQUE (document_id, branch_name),
    INDEX idx_document_branch (document_id, branch_name)
);

-- Commits table
CREATE TABLE commits (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commit_hash VARCHAR(64) UNIQUE NOT NULL,
    branch_id UUID REFERENCES branches(id) ON DELETE CASCADE,
    version_id UUID REFERENCES versions(id) ON DELETE CASCADE,
    parent_commit_hash VARCHAR(64),
    commit_message TEXT NOT NULL,
    author VARCHAR(255) NOT NULL,
    commit_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB,

    INDEX idx_branch (branch_id),
    INDEX idx_commit_hash (commit_hash)
);

-- Version Files table
CREATE TABLE version_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id UUID REFERENCES versions(id) ON DELETE CASCADE,
    file_name VARCHAR(500) NOT NULL,
    file_path VARCHAR(1000),
    content_type VARCHAR(100),
    file_size BIGINT,
    checksum_md5 VARCHAR(32),
    checksum_sha256 VARCHAR(64),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_version (version_id)
);

-- Version Changes table
CREATE TABLE version_changes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id UUID REFERENCES versions(id) ON DELETE CASCADE,
    change_type VARCHAR(20) CHECK (change_type IN ('added', 'modified', 'deleted')),
    file_path VARCHAR(1000),
    size_delta BIGINT,
    diff_summary JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_version (version_id)
);

-- Tags table
CREATE TABLE tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    tag_name VARCHAR(100) NOT NULL,
    tag_value TEXT,
    tag_type VARCHAR(20) DEFAULT 'custom',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_document (document_id),
    INDEX idx_tag_name (tag_name),
    INDEX idx_tag_type (tag_type)
);

-- Search Index table
CREATE TABLE search_index (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
    version_id UUID REFERENCES versions(id) ON DELETE CASCADE,
    content_text TEXT,
    search_vector TSVECTOR,
    language VARCHAR(10) DEFAULT 'english',
    indexed_metadata JSONB,
    indexed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_document (document_id),
    INDEX idx_search_vector USING GIN (search_vector)
);

-- Create trigger for automatic tsvector update
CREATE TRIGGER search_vector_update
BEFORE INSERT OR UPDATE ON search_index
FOR EACH ROW
EXECUTE FUNCTION
  tsvector_update_trigger(search_vector, 'pg_catalog.english', content_text);

-- Webhook Events table
CREATE TABLE webhook_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id VARCHAR(255) UNIQUE NOT NULL,
    source_system_id UUID REFERENCES source_systems(id),
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    signature VARCHAR(255),
    is_verified BOOLEAN DEFAULT FALSE,
    status VARCHAR(50) DEFAULT 'pending',
    error_message TEXT,
    retry_count INT DEFAULT 0,
    received_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_event_id (event_id),
    INDEX idx_status (status),
    INDEX idx_source_system (source_system_id),
    INDEX idx_received_at (received_at)
);

-- Archive Jobs table
CREATE TABLE archive_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id VARCHAR(255) UNIQUE NOT NULL,
    webhook_event_id UUID REFERENCES webhook_events(id),
    document_id UUID REFERENCES documents(id),
    status VARCHAR(50) DEFAULT 'queued',
    stage VARCHAR(50),
    progress_percent INT DEFAULT 0,
    error_message TEXT,
    job_metadata JSONB,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    retry_count INT DEFAULT 0,

    INDEX idx_job_id (job_id),
    INDEX idx_status (status),
    INDEX idx_webhook_event (webhook_event_id)
);

-- Source Systems table
CREATE TABLE source_systems (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    system_name VARCHAR(255) UNIQUE NOT NULL,
    system_code VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    webhook_secret VARCHAR(255) NOT NULL,
    api_endpoint VARCHAR(500),
    auth_config JSONB,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Retention Policies table
CREATE TABLE retention_policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_name VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    retention_days INT NOT NULL,
    auto_delete BOOLEAN DEFAULT FALSE,
    grace_period_days INT DEFAULT 7,
    applies_to_tag VARCHAR(100),
    applies_to_source VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Audit Logs table
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    document_id UUID REFERENCES documents(id),
    action VARCHAR(50) NOT NULL,
    resource_type VARCHAR(50),
    resource_id UUID,
    changes JSONB,
    ip_address VARCHAR(45),
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_user (user_id),
    INDEX idx_document (document_id),
    INDEX idx_action (action),
    INDEX idx_created_at (created_at)
);

-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(100) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'user',
    is_active BOOLEAN DEFAULT TRUE,
    last_login TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- API Keys table
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    key_name VARCHAR(255) NOT NULL,
    api_key_hash VARCHAR(255) UNIQUE NOT NULL,
    key_prefix VARCHAR(20),
    permissions TEXT[],
    expires_at TIMESTAMP,
    last_used_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,

    INDEX idx_user (user_id),
    INDEX idx_key_hash (api_key_hash)
);

-- Cleanup Jobs table
CREATE TABLE cleanup_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_type VARCHAR(50) NOT NULL,
    status VARCHAR(50) DEFAULT 'running',
    documents_processed INT DEFAULT 0,
    documents_deleted INT DEFAULT 0,
    storage_freed_bytes BIGINT DEFAULT 0,
    error_message TEXT,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    job_details JSONB
);

-- S3 Metadata table
CREATE TABLE s3_metadata (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    version_id UUID REFERENCES versions(id) ON DELETE CASCADE,
    s3_bucket VARCHAR(255) NOT NULL,
    s3_key VARCHAR(1000) UNIQUE NOT NULL,
    s3_version_id VARCHAR(255),
    etag VARCHAR(255),
    size_bytes BIGINT,
    storage_class VARCHAR(50) DEFAULT 'STANDARD',
    s3_metadata JSONB,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_accessed TIMESTAMP,

    INDEX idx_version (version_id),
    INDEX idx_s3_key (s3_key)
);

-- Search Queries table
CREATE TABLE search_queries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    query_text TEXT NOT NULL,
    query_filters JSONB,
    results_count INT,
    response_time_ms INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    INDEX idx_user (user_id),
    INDEX idx_created_at (created_at)
);
```

## Sample Queries

### Get Document Version History
```sql
SELECT
    v.version_number,
    v.commit_hash,
    v.commit_message,
    v.author,
    v.created_at,
    v.compressed_size,
    v.original_size,
    v.compression_ratio
FROM versions v
WHERE v.document_id = 'doc-uuid'
ORDER BY v.created_at DESC;
```

### Full-Text Search Documents
```sql
SELECT
    d.document_id,
    d.name,
    si.content_text,
    ts_rank(si.search_vector, query) AS rank
FROM documents d
JOIN search_index si ON d.id = si.document_id
CROSS JOIN plainto_tsquery('english', 'quarterly report') AS query
WHERE si.search_vector @@ query
ORDER BY rank DESC
LIMIT 20;
```

### Get Version Diff Between Two Commits
```sql
SELECT
    vc.change_type,
    vc.file_path,
    vc.size_delta,
    vc.diff_summary
FROM version_changes vc
JOIN versions v ON vc.version_id = v.id
WHERE v.commit_hash = 'new-commit-hash'
ORDER BY vc.change_type, vc.file_path;
```

### Find Documents Eligible for Cleanup
```sql
SELECT
    d.document_id,
    d.name,
    d.retention_until,
    rp.policy_name,
    d.size_bytes
FROM documents d
LEFT JOIN retention_policies rp ON rp.is_active = TRUE
WHERE d.retention_until < CURRENT_TIMESTAMP
AND d.is_deleted = FALSE
ORDER BY d.retention_until ASC;
```

### Track Webhook Processing Performance
```sql
SELECT
    we.event_type,
    we.status,
    COUNT(*) as count,
    AVG(EXTRACT(EPOCH FROM (we.processed_at - we.received_at))) as avg_processing_time
FROM webhook_events we
WHERE we.received_at >= NOW() - INTERVAL '24 hours'
GROUP BY we.event_type, we.status;
```

### Get Branch History
```sql
SELECT
    b.branch_name,
    c.commit_hash,
    c.commit_message,
    c.author,
    c.commit_date
FROM branches b
JOIN commits c ON b.id = c.branch_id
WHERE b.document_id = 'doc-uuid'
AND b.branch_name = 'main'
ORDER BY c.commit_date DESC;
```

## Key Features

### 1. Git-Like Versioning
- Commit hashes (SHA-256) for unique version identification
- Parent-child relationships for version history tree
- Branch support (main, archive, historical)
- Diff tracking between versions

### 2. Full-Text Search
- PostgreSQL tsvector for efficient full-text search
- Automatic search vector updates via triggers
- Ranked search results
- Metadata indexing

### 3. Event-Driven Architecture
- Webhook event tracking
- Asynchronous job processing
- Retry logic with counters
- Stage-based progress tracking

### 4. Retention Management
- Flexible policy definitions
- Tag-based and source-based rules
- Grace period for soft deletes
- Cleanup job history

### 5. Audit & Compliance
- Complete action audit trail
- Change tracking (JSON diffs)
- IP and user agent logging
- Resource-level tracking

### 6. Performance Optimization
- Strategic indexes on frequently queried fields
- JSONB for flexible metadata
- Separate search index table
- S3 metadata caching

## Migration Strategy

### Initial Setup
```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Enable full-text search extension
CREATE EXTENSION IF NOT EXISTS "pg_trgm";

-- Create custom types
CREATE TYPE document_status AS ENUM ('active', 'archived', 'deleted');
CREATE TYPE job_status AS ENUM ('queued', 'processing', 'completed', 'failed');
```

### Backup Strategy
- Daily full database backups
- Point-in-time recovery enabled
- Separate S3 bucket for database dumps
- 30-day backup retention

---

*Database Design Version*: 1.0
*Last Updated*: 2025-10-30
*Optimized For*: PostgreSQL 14+
