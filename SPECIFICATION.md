# Document Archiver System Specification

## 1. Overview

### 1.1 Purpose
The Document Archiver is a Node.js-based document management system designed to automatically archive documents received via webhooks, compress them, store them in AWS S3 with git-like versioning capabilities, and provide full-text search functionality.

### 1.2 Scope
This system handles small-scale archival operations (< 1GB/day, hundreds of documents) with event-driven architecture, supporting time-based retention policies and authenticated access.

## 2. System Architecture

### 2.1 Deployment Model
- **Type**: Standalone Node.js service
- **Runtime**: Node.js LTS (v18+)
- **Process Manager**: PM2 or systemd for service management
- **Environment**: Can run on EC2, Docker container, or on-premises server

### 2.2 High-Level Architecture
```
External System → Webhook → Archiver Service → Processing Pipeline
                                ↓
                          Compression (ZIP)
                                ↓
                          Version Control
                                ↓
                          AWS S3 Storage
                                ↓
                          Search Index
```

## 3. Functional Requirements

### 3.1 Document Ingestion
- **Trigger Mechanism**: Webhook-based event system
- **Input Format**: JSON payload containing:
  - Document metadata (name, type, timestamp, author)
  - Document content (base64 encoded or URL to fetch)
  - Custom tags/categories
  - Source system identifier

### 3.2 Document Processing
1. **Validation**: Verify webhook authenticity and payload structure
2. **Fetching**: Download document from API/URL if not embedded
3. **Metadata Extraction**: Extract relevant metadata for indexing
4. **Compression**: Create ZIP archive of document(s)
5. **Versioning**: Implement git-like version control
6. **Storage**: Upload to S3 with date-based organization

### 3.3 Storage Organization

#### 3.3.1 S3 Bucket Structure
```
bucket-name/
├── archives/
│   ├── 2025/
│   │   ├── 10/
│   │   │   ├── 30/
│   │   │   │   ├── {document-id}-v1.zip
│   │   │   │   ├── {document-id}-v2.zip
│   │   │   │   └── ...
├── metadata/
│   └── {document-id}.json
└── version-history/
    └── {document-id}/
        ├── HEAD
        ├── branches/
        └── commits/
```

#### 3.3.2 Date-Based Organization
- Archives organized by year/month/day hierarchy
- Timestamp format: ISO 8601 (YYYY-MM-DD)
- Timezone: UTC

### 3.4 Compression
- **Format**: ZIP (standard DEFLATE algorithm)
- **Library**: JSZip or AdmZip
- **Compression Level**: Balanced (medium compression)
- **File Naming**: `{document-id}-v{version}.zip`

### 3.5 Version Control

#### 3.5.1 Git-Like Versioning Model
- **Commit-based**: Each archive creates a commit
- **Branching**: Support for branches (main, archive, historical)
- **History**: Full version history with parent references
- **Diff Storage**: Store delta changes where efficient

#### 3.5.2 Version Metadata
```json
{
  "documentId": "doc-12345",
  "version": "v2",
  "commit": "abc123def456",
  "parent": "789ghi012jkl",
  "branch": "main",
  "timestamp": "2025-10-30T08:00:00Z",
  "author": "system-name",
  "message": "Updated quarterly report",
  "changes": {
    "added": ["page5.pdf"],
    "modified": ["index.html"],
    "deleted": []
  }
}
```

### 3.6 Retention Policies
- **Time-Based Deletion**: Configurable retention period
- **Configuration**: Environment variable or config file
- **Default**: 365 days (1 year)
- **Cleanup Job**: Daily cron job to remove expired archives
- **Grace Period**: 7-day soft delete before permanent removal

### 3.7 Search and Retrieval

#### 3.7.1 Full-Text Search
- **Search Engine**: Elasticsearch or lightweight alternative (e.g., MiniSearch, FlexSearch)
- **Indexed Fields**:
  - Document content (extracted from archives)
  - Metadata (filename, author, tags)
  - Timestamps
  - Version information
- **Search Operations**:
  - Keyword search
  - Phrase search
  - Boolean operators (AND, OR, NOT)
  - Wildcard and fuzzy matching

#### 3.7.2 Retrieval API
- REST API endpoints for document retrieval
- Support for downloading specific versions
- Bulk download capabilities
- Preview generation for common formats

## 4. Technical Specifications

### 4.1 Technology Stack
- **Runtime**: Node.js v18+
- **Framework**: Express.js for webhook endpoints
- **Storage SDK**: AWS SDK v3 for JavaScript
- **Compression**: JSZip or AdmZip
- **Search**: FlexSearch (lightweight) or Elasticsearch (enterprise)
- **Database**: SQLite (metadata) or PostgreSQL (production)
- **Logging**: Winston or Pino
- **Testing**: Jest

### 4.2 API Endpoints

#### 4.2.1 Webhook Endpoint
```
POST /webhook/archive
Headers:
  - Content-Type: application/json
  - X-Webhook-Signature: HMAC-SHA256 signature
Body:
{
  "documentId": "doc-12345",
  "sourceSystem": "cms-prod",
  "document": {
    "name": "quarterly-report.pdf",
    "contentUrl": "https://api.example.com/docs/12345",
    "contentType": "application/pdf",
    "size": 1048576,
    "metadata": {
      "author": "John Doe",
      "createdAt": "2025-10-30T08:00:00Z",
      "tags": ["financial", "Q4", "2025"]
    }
  },
  "branch": "main",
  "commitMessage": "Updated quarterly report with final numbers"
}
```

#### 4.2.2 Search Endpoint
```
GET /api/search?q={query}&from={date}&to={date}&limit={n}
Response:
{
  "results": [
    {
      "documentId": "doc-12345",
      "version": "v2",
      "score": 0.95,
      "snippet": "...matching text...",
      "metadata": {...}
    }
  ],
  "total": 42,
  "took": 23
}
```

#### 4.2.3 Retrieval Endpoints
```
GET /api/documents/{documentId}
GET /api/documents/{documentId}/versions
GET /api/documents/{documentId}/versions/{version}/download
GET /api/documents/{documentId}/diff/{version1}..{version2}
```

### 4.3 Database Schema

#### 4.3.1 Documents Table
```sql
CREATE TABLE documents (
  id VARCHAR(255) PRIMARY KEY,
  name VARCHAR(500) NOT NULL,
  source_system VARCHAR(100),
  content_type VARCHAR(100),
  size_bytes INTEGER,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  archived_at TIMESTAMP,
  retention_until TIMESTAMP,
  current_version VARCHAR(50),
  INDEX idx_retention (retention_until),
  INDEX idx_created (created_at)
);
```

#### 4.3.2 Versions Table
```sql
CREATE TABLE versions (
  commit_hash VARCHAR(64) PRIMARY KEY,
  document_id VARCHAR(255) REFERENCES documents(id),
  version_number VARCHAR(50),
  parent_commit VARCHAR(64),
  branch VARCHAR(100) DEFAULT 'main',
  s3_key VARCHAR(1000),
  commit_message TEXT,
  author VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  metadata JSONB,
  INDEX idx_document (document_id),
  INDEX idx_branch (document_id, branch)
);
```

#### 4.3.3 Tags Table
```sql
CREATE TABLE tags (
  id SERIAL PRIMARY KEY,
  document_id VARCHAR(255) REFERENCES documents(id),
  tag_name VARCHAR(100),
  tag_value TEXT,
  INDEX idx_document_tag (document_id, tag_name)
);
```

### 4.4 Configuration

#### 4.4.1 Environment Variables
```bash
# Service Configuration
NODE_ENV=production
PORT=3000
LOG_LEVEL=info

# AWS Configuration
AWS_REGION=us-east-1
AWS_S3_BUCKET=archiver-documents
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...

# Webhook Security
WEBHOOK_SECRET=...
WEBHOOK_SIGNATURE_HEADER=X-Webhook-Signature

# Database
DATABASE_URL=postgresql://user:pass@host:5432/archiver

# Retention
RETENTION_DAYS=365
CLEANUP_CRON=0 2 * * *

# Search
SEARCH_ENGINE=flexsearch
SEARCH_INDEX_PATH=/data/search-index

# Compression
COMPRESSION_LEVEL=6
MAX_ARCHIVE_SIZE_MB=100
```

## 5. Security Requirements

### 5.1 Authentication
- **Webhook Verification**: HMAC-SHA256 signature validation
- **Shared Secret**: Pre-shared key between source system and archiver
- **Signature Header**: Custom header (e.g., X-Webhook-Signature)
- **Timestamp Validation**: Reject requests older than 5 minutes

### 5.2 Webhook Security Implementation
```javascript
function verifyWebhookSignature(payload, signature, secret) {
  const hmac = crypto.createHmac('sha256', secret);
  const expectedSignature = hmac.update(payload).digest('hex');
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}
```

### 5.3 AWS Security
- **IAM Roles**: Use IAM roles for EC2/container access
- **Least Privilege**: Minimal S3 permissions (PutObject, GetObject, DeleteObject)
- **Bucket Policies**: Restrict access to archiver service only
- **VPC**: Deploy in private subnet if possible

### 5.4 Data Protection
- **Encryption in Transit**: HTTPS/TLS 1.2+ for all API communications
- **S3 Encryption**: Server-side encryption (SSE-S3 or SSE-KMS)
- **Secrets Management**: Use AWS Secrets Manager or environment variables

## 6. Operational Requirements

### 6.1 Logging
- **Framework**: Winston or Pino
- **Log Levels**: ERROR, WARN, INFO, DEBUG
- **Log Format**: JSON structured logs
- **Log Rotation**: Daily rotation, keep 30 days
- **Key Events to Log**:
  - Webhook received
  - Document processing started/completed
  - Archive uploaded to S3
  - Search index updated
  - Errors and exceptions
  - Retention policy cleanup

### 6.2 Monitoring
- **Health Check Endpoint**: GET /health
- **Metrics to Track**:
  - Webhook requests per minute
  - Processing duration (p50, p95, p99)
  - S3 upload success rate
  - Archive size statistics
  - Error rate
  - Queue depth (if using message queue)

### 6.3 Error Handling
- **Validation Errors**: Return 400 Bad Request with error details
- **Authentication Errors**: Return 401 Unauthorized
- **Processing Errors**: Return 500 Internal Server Error
- **Retry Logic**: Automatic retry with exponential backoff (max 3 attempts)
- **Error Notifications**: Log to error tracking service (optional)

### 6.4 Performance Requirements
- **Webhook Response Time**: < 2 seconds (async processing)
- **Archive Processing**: < 30 seconds per document
- **Search Query Response**: < 1 second for typical queries
- **Concurrent Webhooks**: Support 10+ concurrent requests
- **Maximum Document Size**: 100 MB per document

## 7. Development Guidelines

### 7.1 Code Structure
```
project-root/
├── src/
│   ├── api/
│   │   ├── webhooks.js
│   │   ├── search.js
│   │   └── retrieval.js
│   ├── services/
│   │   ├── archiver.js
│   │   ├── compression.js
│   │   ├── versioning.js
│   │   ├── storage.js
│   │   └── search.js
│   ├── models/
│   │   ├── document.js
│   │   └── version.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── validation.js
│   ├── utils/
│   │   ├── logger.js
│   │   └── config.js
│   └── index.js
├── tests/
│   ├── unit/
│   └── integration/
├── config/
│   └── default.json
├── scripts/
│   └── cleanup-retention.js
├── package.json
└── README.md
```

### 7.2 Testing Strategy
- **Unit Tests**: 80%+ code coverage
- **Integration Tests**: Test webhook → S3 flow
- **End-to-End Tests**: Complete archival and retrieval cycle
- **Performance Tests**: Load testing with realistic data volumes

### 7.3 Documentation Requirements
- README with setup instructions
- API documentation (OpenAPI/Swagger)
- Architecture diagrams
- Deployment guide
- Troubleshooting guide

## 8. Future Enhancements

### 8.1 Potential Features (Out of Scope for v1)
- Web UI for browsing archives
- Advanced metrics and analytics dashboard
- Support for multiple cloud providers (GCS, Azure)
- Encryption at rest with customer-managed keys
- Webhook replay functionality
- Advanced retention policies (size-based, custom rules)
- Integration with document management systems
- Preview generation for images and PDFs
- Email notifications for archival events

### 8.2 Scalability Considerations
- Message queue integration (SQS/RabbitMQ) for high throughput
- Horizontal scaling with multiple service instances
- Distributed search with Elasticsearch cluster
- CDN integration for fast retrieval
- Database connection pooling and read replicas

## 9. Success Metrics

### 9.1 Key Performance Indicators
- Archival success rate: > 99.9%
- Average processing time: < 30 seconds
- Search accuracy: > 95% relevant results
- System uptime: 99.5%
- Storage cost per document: < $0.01/month

### 9.2 User Satisfaction Metrics
- Document retrieval time: < 5 seconds
- Search result relevance
- System reliability and data integrity

## 10. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| S3 outage | High | Low | Implement local queue for retry |
| Large document overload | Medium | Medium | Implement size limits and throttling |
| Webhook authentication bypass | High | Low | Use strong HMAC keys, rotate regularly |
| Search index corruption | Medium | Low | Daily backups, automated recovery |
| Retention cleanup errors | Medium | Medium | Soft delete with grace period |

## 11. Acceptance Criteria

### 11.1 Minimum Viable Product (MVP)
- [ ] Receive and authenticate webhooks
- [ ] Download documents from API
- [ ] Compress documents into ZIP format
- [ ] Implement basic version control (sequential versions)
- [ ] Upload archives to S3 with date-based structure
- [ ] Time-based retention policy
- [ ] Basic full-text search functionality
- [ ] Document retrieval API
- [ ] Health check and logging

### 11.2 Production Ready
- [ ] Git-like versioning with branching
- [ ] Comprehensive error handling and retries
- [ ] Performance benchmarks met
- [ ] Security audit passed
- [ ] Documentation complete
- [ ] Monitoring and alerting configured
- [ ] Load testing completed

## 12. Timeline Estimate

- **Phase 1 - Core Archival** (2-3 weeks): Webhook, compression, S3 upload
- **Phase 2 - Versioning** (2 weeks): Git-like version control implementation
- **Phase 3 - Search** (1-2 weeks): Full-text search integration
- **Phase 4 - Retrieval** (1 week): API endpoints for document retrieval
- **Phase 5 - Production** (1 week): Monitoring, testing, deployment

**Total Estimated Time**: 7-9 weeks

---

*Document Version*: 1.0
*Last Updated*: 2025-10-30
*Author*: Claude Code
