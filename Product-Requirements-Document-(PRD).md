# PRD - Protein Classifier ML Pipeline

*Created with Wisary*

---

## Executive Summary

Deliver a fast and accurate protein disorder prediction service enabling analysis of millions of sequences for bioinformatics use cases.

**Key Metrics:**
- **Latency:** <50ms P95 per sequence
- **Throughput:** 12,750 sequences/second system-wide  
- **Accuracy:** ≥84% on independent benchmarks
- **Uptime:** 99.5% monthly SLA
- **Free Tier:** 1,000 sequences/day, 100 requests/minute

---

## Project Goals

### Primary Use Cases

1. **Drug Discovery** - Identify intrinsically disordered regions (IDRs) for high-throughput screening
2. **Database Annotation** - Annotate UniProt, PDB, and custom proteomes at scale
3. **Research Integration** - Embed into proteomics pipelines and structural biology workflows
4. **Tool Development** - Enable microservice integration in computational biology platforms

### Scope

**In Scope:**
- Binary disorder classification (structured vs. disordered)
- Single-sequence predictions (batch in v1.1)
- JSON and FASTA input formats
- Biophysics-based (non-ML) classification

**Explicit Exclusions:**
- Secondary/tertiary structure prediction
- DNA/RNA sequence analysis
- Custom model training
- Real-time streaming
- Long-term sequence storage

---

## Success Metrics

### Technical KPIs

| Metric | Target | Priority |
|--------|--------|----------|
| P95 Latency | <50ms | Must-have |
| Throughput | 12,750 seq/sec | Must-have |
| Accuracy | ≥84% | Must-have |
| Uptime | 99.5% monthly | Must-have |
| Error Rate | <0.5% (excl. user errors) | Must-have |

### Business Outcomes

- 100+ active free tier API keys within 3 months
- 50+ GitHub stars within 6 months
- 3+ research groups using service within 6 months
- 5+ premium feature inquiries within 6 months

---

## User Personas

### Primary: Bioinformatics Researcher

**Role:** Academic scientist, PI in computational/structural biology lab

**Goals:**
- Large-scale protein disorder analysis
- Integrate into research pipelines
- Scientifically interpretable results

**Pain Points:**
- ML tools require GPU resources
- Poor scaling for millions of sequences
- Opaque algorithms hurt reproducibility

### Primary: Developer / Bioinformatics Engineer

**Role:** Software developer building tools for labs/biotech/pharma

**Goals:**
- Seamless API integration
- Clear documentation and automation
- Cost-effective scaling

**Pain Points:**
- Lack of OpenAPI/Swagger docs
- Inadequate throughput and reliability
- Costly GPU-bound services

---

## Product Roadmap

### v1.0 (Launch)
- Single-sequence REST API
- JSON & FASTA input
- Binary classification output
- Free tier (1,000 seq/day)
- Interactive documentation
- AWS ECS Fargate deployment

### v1.1 (Q2 2026 - 3 months post-launch)
- Batch endpoint (50 sequences/request)
- Per-sequence confidence scores
- Usage analytics dashboard
- Python SDK beta

### v1.5 (Q3 2026 - 6 months post-launch)
- Node.js SDK
- Disorder region boundaries
- Premium tier pilot

### v2.0 (Q4 2026 - 9 months post-launch)
- Premium tier GA with SLA
- Enterprise SSO
- AlphaFold integration
- Sliding-window per-residue model (R&D)

---

## Functional Requirements

### Input & Output

**Input Formats:**
- JSON: `{"id": "...", "sequence": "ACDEFG..."}`
- FASTA: Standard format with header

**Constraints:**
- Single sequence per request (v1.0)
- Max 10,000 amino acids per sequence
- Standard amino acid codes only

**Output Schema:**
```json
{
  "id": "user-provided-id",
  "classification": "structured" | "disordered",
  "confidence": 0.0-1.0,
  "conditions_met": integer,
  "processing_time_ms": float,
  "sequence_length": integer,
  "api_version": "v1.0.0"
}
```

### API Authentication & Rate Limiting

- **Authentication:** API key required for all endpoints
- **Daily Quota:** 1,000 sequences per 24-hour rolling window
- **Rate Limit:** 100 requests/minute
- **Error Response:** HTTP 429 with retry-after header

### Error Handling

**Standardized Errors:**
- HTTP 400: Invalid input (malformed JSON/FASTA)
- HTTP 401: Invalid/missing API key
- HTTP 429: Rate limit exceeded
- HTTP 500: Internal server error

**Error Schema:**
```json
{
  "error_code": "ERR_INVALID_FASTA",
  "message": "Human-readable description",
  "details": "Optional context"
}
```

---

## Non-Functional Requirements

### Performance

- **Latency:** P95 <50ms per sequence under load
- **Throughput:** 12,750 sequences/second system-wide
- **Auto-scaling:** Dynamic ECS Fargate scaling
- **Cold Start:** <1 minute to meet latency SLA

### Reliability

- **Uptime:** 99.5% monthly (external monitoring)
- **Self-Healing:** Automatic container restarts
- **Zero-Downtime Deploys:** Rolling/blue-green updates
- **Rollback:** Last known good version available

### Security & Privacy

**Data Handling:**
- ✅ In-memory processing only
- ✅ No sequence persistence or logging
- ✅ Audit logs: metadata only (timestamp, user ID, length, latency)
- ✅ 30-day log retention, then auto-delete
- ✅ HTTPS/TLS 1.3 enforced
- ❌ No GDPR/HIPAA/SOC2 at launch

**Authentication:**
- API keys encrypted at rest
- Self-service key rotation
- Immediate revocation support

### Monitoring & Observability

**CloudWatch Alarms:**
- API error rate >0.5% → SNS alert
- P95 latency >50ms (5 min sustained) → SNS alert
- Throughput drops >20% → SNS alert
- ECS CPU >80% (10 min) → auto-scale
- Daily cost >$10 → SNS alert

**Metrics Dashboard:**
- Request count (24h)
- P50/P95/P99 latency
- Error rate breakdown
- ECS task CPU/memory
- Cost trends (30 days)

---

## Deployment & Infrastructure

### Stack

- **Compute:** AWS ECS Fargate (auto-scaling)
- **CI/CD:** GitHub Actions
- **IaC:** Terraform
- **Containers:** Docker
- **Monitoring:** AWS CloudWatch
- **TLS:** AWS ACM

### Environments

- **Development:** Local + AWS dev account
- **Staging:** Isolated AWS resources
- **Production:** Prod AWS account with separate credentials

### Cost Targets

- Free tier volumes: <$200/month
- Quarterly cost optimization reviews

---

## Compliance & Legal

### Research Use Only

**Explicit Disclaimers:**
- Not for clinical diagnostics
- No FDA/CE clearance
- No GDPR/HIPAA compliance at v1.0
- Users responsible for PII anonymization

**Terms of Service Must State:**
- Research-use only
- No EU data residency guarantee
- No DPA available
- Service processes in AWS us-east-1

### Excluded User Segments

- Government/defense (air-gapped requirements)
- HIPAA-regulated clinical workflows
- EU-only data residency requirements
- High-assurance/FedRAMP environments

---

## Dependencies

### External Services

- AWS ECS Fargate (container orchestration)
- AWS CloudWatch (monitoring)
- AWS ACM (TLS certificates)
- Terraform Cloud/S3 (state management)

### Benchmark Datasets

- DisProt, CAID challenge sets
- Licensed for research and commercial use

### Team Dependencies

- DevOps: Infrastructure, CI/CD, deployment
- Security: Pre-launch audit, vulnerability scanning
- Backend: API implementation, classifier integration
- Documentation: OpenAPI docs, user guides

---

## Assumptions & Validation

### Key Assumptions

1. Target users comfortable with REST APIs
2. Demand for high-throughput without GPU requirements
3. Batch over real-time acceptable for initial users
4. Open biophysics algorithms preferred over black-box ML
5. Free tier (1,000 seq/day) sufficient for validation use

### Validation Plan

- Track API adoption and throughput
- User interviews/surveys for workflow fit
- Monitor support requests for deployment preferences
- Analyze premium feature inquiries

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| AWS service outage | Service down | Multi-AZ deployment, monitoring |
| Cost overrun | Budget exceeded | CloudWatch cost alarms, quotas |
| Security breach | Data exposure | No sequence storage, audit logs, TLS 1.3 |
| Accuracy regression | User trust loss | Automated benchmark testing in CI/CD |
| Insufficient demand | Low adoption | Free tier, clear docs, GitHub marketing |

---

**Document Version:** 1.0  
**Last Updated:** 2024  
**Status:** Approved for v1.0 Development