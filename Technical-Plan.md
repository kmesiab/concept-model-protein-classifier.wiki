# Technical Plan - Protein Classifier ML Pipeline

*Created with Wisary*

---

## Executive Summary

Cloud-native, containerized deployment of a stateless protein disorder prediction API on AWS ECS Fargate, with full automation via Terraform and GitHub Actions. Architecture prioritizes speed (<50ms P95), scalability (12,750 seq/sec), and privacy (no data persistence).

---

## Infrastructure Architecture

### AWS ECS Fargate

**Compute Platform:**
- Serverless container orchestration
- Automatic horizontal scaling based on CPU/memory/request rate
- Multi-AZ deployment for high availability
- No EC2 server management required

**Key Features:**
- **Containerization:** Docker containers for API service
- **Auto-scaling:** Dynamic task scaling (1-50 tasks)
- **Load Balancing:** AWS Application Load Balancer (ALB) for traffic distribution
- **Network Security:** VPC with private subnets, security groups restricting HTTPS (TLS 1.3)

---

## Deployment & CI/CD

### GitHub Actions Pipeline

**Automated Workflow:**

```yaml
Triggers:
  - Push to main branch
  - Pull request to main
  - Manual dispatch

Stages:
  1. Build:
     - Docker image build
     - Push to AWS ECR
  
  2. Test:
     - Unit tests
     - Integration tests
     - Security scans (Trivy)
  
  3. Deploy:
     - Terraform plan
     - Terraform apply (staging → production)
     - Rolling deployment (zero downtime)
```

**Deployment Strategy:**
- Blue/green or rolling updates
- Health checks before traffic switch
- Automatic rollback on failure

---

## Infrastructure as Code (Terraform)

### Managed Resources

**Compute & Networking:**
- ECS Cluster, Service, Task Definitions
- VPC, Subnets, Security Groups
- Application Load Balancer
- Route53 DNS (optional)

**Storage & Data:**
- No persistent storage (stateless)
- Redis/ElastiCache for API key validation (in-memory only)

**Monitoring & Logging:**
- CloudWatch Logs (30-day retention)
- CloudWatch Alarms (latency, error rate, cost)
- CloudWatch Dashboards

**Security:**
- AWS ACM for TLS certificates
- IAM roles with least-privilege policies
- Secrets Manager for sensitive config

### State Management

- **Backend:** S3 bucket with DynamoDB locking
- **Environments:** Separate state files for dev/staging/prod

---

## Data Architecture

### Stateless Design

**No Persistent Storage:**
- ✅ All sequences processed in-memory only
- ✅ No databases for sequence data
- ✅ No S3/EBS volumes for sequence content
- ✅ Results returned and discarded immediately

**Audit Logs (Metadata Only):**
- CloudWatch Logs capture:
  - Timestamp
  - User ID (API key hash)
  - Sequence length
  - Processing time
  - Response status
- ❌ Never log sequence content
- 30-day automatic retention/deletion

---

## API Key Management

### Storage & Validation

**In-Memory Key Store:**
- Redis or ElastiCache for rapid lookup
- Keys stored as hashed values
- Metadata: creation date, status, quota counters

**Key Lifecycle:**
1. **Generation:** Admin interface or self-service portal
2. **Distribution:** Secure delivery at registration
3. **Validation:** Every request checks key validity and quota
4. **Rotation:** User-initiated via management endpoint
5. **Revocation:** Immediate invalidation (propagates in <5 min)

---

## API Documentation

### OpenAPI/Swagger

**Auto-Generated Docs:**
- OpenAPI 3.x specification
- Maintained in repository alongside code
- Automatically published with each deployment

**Interactive Features:**
- Try-it-out functionality
- Authentication with user API keys
- Example requests/responses for JSON and FASTA
- Full error code documentation

**CI/CD Integration:**
- Documentation updates block deployment if out of sync
- Ensures 100% endpoint coverage

---

## Monitoring & Observability

### CloudWatch Alarms

| Metric | Threshold | Action |
|--------|-----------|--------|
| P95 Latency | >50ms (5 min) | SNS alert to ops |
| Error Rate | >0.5% | SNS alert + investigation |
| Throughput Drop | >20% decrease | SNS alert + autoscale check |
| ECS CPU | >80% (10 min) | Trigger autoscale |
| Daily Cost | >$10 | SNS alert to finance |

### CloudWatch Dashboard

**Real-Time Metrics:**
- Request count (24h rolling)
- P50/P95/P99 latency
- Error rate by type (4xx vs 5xx)
- ECS task count and utilization
- Cost trends (30 days)

### Logging

**Structured JSON Logs:**
```json
{
  "timestamp": "2026-01-01T10:00:00Z",
  "request_id": "uuid",
  "user_id": "hashed_api_key",
  "sequence_length": 150,
  "processing_time_ms": 42,
  "classification": "disordered",
  "confidence": 0.89,
  "status": 200
}
```

**Log Insights:**
- Query for debugging and analysis
- Automated anomaly detection
- 30-day retention, then auto-delete

---

## Security Architecture

### Network Security

**TLS/HTTPS Enforcement:**
- AWS ACM-managed certificates
- TLS 1.3 only (reject older versions)
- HSTS headers enabled
- HTTP requests rejected (no redirect)

**Network Isolation:**
- Tasks run in private VPC subnets
- No public IP addresses on containers
- ALB in public subnet handles ingress
- Security groups restrict traffic to HTTPS only

### API Security

**Authentication:**
- API key required for all endpoints
- Keys validated against in-memory store
- Rate limiting per key (100 req/min)
- Daily quota enforcement (1,000 seq/day)

**Input Validation:**
- Max sequence length: 10,000 amino acids
- Schema validation for JSON
- FASTA format validation
- Malformed requests rejected with 400

---

## Performance Optimization

### Latency Targets

**P95 <50ms per sequence:**
- In-memory biophysics classifier (no GPU)
- Optimized Go or Python implementation
- No database lookups in prediction path
- Pre-warmed containers (no cold starts)

### Throughput Targets

**12,750 sequences/second system-wide:**
- Auto-scaling: 1-50 ECS tasks
- Each task handles ~250-500 seq/sec
- ALB distributes load across tasks
- Horizontal scaling based on CPU/memory

### Caching Strategy

**What to Cache:**
- API key validation results (Redis, 5 min TTL)
- Rate limit counters (Redis, atomic operations)

**What NOT to Cache:**
- Prediction results (privacy requirement)
- Sequence data (no persistence allowed)

---

## Cost Management

### Target Costs

**Free Tier (1,000 seq/day):**
- <$200/month at launch volumes
- Scales with user adoption

**Cost Breakdown:**
- ECS Fargate tasks: ~$100-150/month
- ALB: ~$20/month
- CloudWatch: ~$10/month
- ElastiCache (Redis): ~$20/month
- ACM, Route53: minimal

### Cost Controls

- CloudWatch alarm on daily spend >$10
- Auto-scaling upper limit (50 tasks)
- Quarterly cost optimization reviews
- Consider Savings Plans or Reserved Capacity for stable growth

---

## Disaster Recovery

### Backup & Recovery

**What to Backup:**
- ✅ Terraform state (S3 with versioning)
- ✅ Application code (Git repository)
- ✅ Docker images (ECR with lifecycle policies)
- ✅ IAM policies and secrets (Terraform-managed)

**What NOT to Backup:**
- ❌ No user sequence data (stateless by design)
- ❌ No prediction results (ephemeral)

### RTO/RPO

- **RTO (Recovery Time Objective):** <24 hours
- **RPO (Recovery Point Objective):** ~0 (no data loss risk, stateless)

**Recovery Procedure:**
1. Restore Terraform state from S3
2. Re-run Terraform apply
3. Deploy latest Docker image from ECR
4. Verify health checks and monitoring

---

## Testing & Quality Assurance

### Automated Testing

**CI Pipeline Tests:**
- Unit tests (classifier logic)
- Integration tests (API endpoints)
- Security scans (Trivy for containers)
- Performance tests (load testing on staging)

**Pre-Deploy Checks:**
- Terraform plan review
- API documentation sync validation
- Health check endpoints responding
- No critical vulnerabilities

### Performance Benchmarking

**Monthly Validation:**
- P95 latency measurement
- Throughput capacity test (12,750 seq/sec)
- Accuracy validation against benchmark datasets
- Cost per request analysis

---

## Scalability & Future Growth

### Horizontal Scaling

**Current Design Supports:**
- 1-50 ECS tasks (auto-scaling)
- 12,750 seq/sec → 637,500 seq/sec potential
- Multi-AZ for availability

**Future Enhancements:**
- Multi-region deployment (global latency reduction)
- Batch processing endpoint (50 seq/request)
- Premium tier with dedicated capacity

### Technology Evolution

**Planned Improvements:**
- Python/Node.js SDKs (v1.1)
- Usage analytics dashboard (v1.5)
- Sliding-window per-residue model (v2.0 R&D)
- On-premises/hybrid deployment option (enterprise v2.0)

---

## Compliance & Legal

### Current Status

**Research Use Only:**
- ❌ No GDPR compliance (no EU data residency)
- ❌ No HIPAA compliance
- ❌ No SOC 2 / ISO 27001
- ❌ Not FDA/CE cleared for clinical use

**User Responsibilities:**
- Anonymize PII before submission
- Do not submit PHI or clinical data
- Service operates in AWS us-east-1 only

### Future Compliance (Roadmap)

**v2.0 Enterprise Features:**
- GDPR compliance (EU region option)
- SOC 2 Type II certification
- HIPAA BAA for healthcare customers
- Data Processing Agreements (DPA)

---

**Document Version:** 1.0  
**Last Updated:** 2024  
**Status:** Approved for v1.0 Deployment