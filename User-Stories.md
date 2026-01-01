# User Stories - Protein Classifier ML Pipeline

_Created with Wisary_

## Overview

The Protein Classifier ML Pipeline is a cloud-based API service designed to rapidly and accurately predict intrinsically disordered regions (IDRs) within protein sequences. Its primary goal is to empower bioinformatics researchers, developers, and structural biology teams to analyze millions of protein sequences at scale without requiring ML exp**Status:** Free tier quotas definedertise or GPU resources.

### Key Features

- High-throughput processing (12,750 sequences/second, P95 <50ms latency)
- REST API endpoints with JSON and FASTA input formats
- Secure, stateless, privacy-conscious architecture
- Robust error handling, rate limiting, and audit logging
- Automated deployment, monitoring, and interactive documentation

---

## User Stories (17 Total)

**Legend:** ✅ DONE | 🚧 PARTIAL | ❌ TODO

### 1. ✅ Submit a Single Protein Sequence for Classification (JSON format)

**As a** Bioinformatics Researcher  
**I want to** submit a protein sequence in JSON format via the API  
**So that** I can receive a fast, accurate binary prediction (structured/disordered) and confidence score

**Key Requirements:**
- POST requests with single sequence in JSON format
- Validation for required fields and amino acid characters
- Max 10,000 amino acids
- Returns: classification, confidence, conditions_met, processing_time_ms, sequence_length, api_version, id
- API key authentication required
- No sequence data persisted or logged

---

### 2. ✅ Submit a Single Protein Sequence for Classification (FASTA format)

**As a** Developer  
**I want to** submit sequences using standard FASTA format  
**So that** I can seamlessly integrate disorder prediction into bioinformatics workflows

**Key Requirements:**
- HTTP POST with valid FASTA format
- Single sequence per request (v1.0)
- Max 10,000 amino acids
- Validates format: header line with '>', followed by valid amino acids
- Returns same response structure as JSON endpoint

---

### 3. ✅ Receive Clear and Actionable Error Messages for Invalid Input

**As a** Developer  
**I want to** receive clear error messages with specific error codes  
**So that** I can quickly debug and correct integration issues

**Key Requirements:**
- Standardized JSON error structure (status, error_code, message, details)
- Distinct error codes: ERR_INVALID_FORMAT, SEQUENCE_TOO_LONG, ERR_UNSUPPORTED_AA
- HTTP status codes: 400 (bad input), 413 (too large), 422 (unprocessable)
- Complete error reference in API documentation

---

### 4. ✅ Obtain Prediction Confidence and Biophysical Feature Metadata

**As a** Bioinformatics Researcher  
**I want to** receive confidence scores and biophysical threshold counts  
**So that** I can interpret result reliability and apply quantitative filters

**Key Requirements:**
- `confidence` field (0-1 float)
- `conditions_met` field (integer count of biophysical criteria satisfied)
- Reproducible for identical input
- Transparent calculation methods documented

---

### 5. ✅ Access Up-to-Date, Interactive API Documentation

**As a** Developer  
**I want to** access interactive documentation with try-it-out functionality  
**So that** I can quickly learn endpoints, schemas, and test live requests

**Key Requirements:**
- Auto-generated from OpenAPI/Swagger spec
- Try-it-out functionality with API key authentication
- Example requests/responses for all endpoints
- Error code reference and usage scenarios
- Version info and changelog links

---

### 6. ✅ Automate Sequence Annotation via API Integration

**As a** Bioinformatics Engineer  
**I want to** programmatically submit sequences from pipelines  
**So that** I can efficiently annotate large-scale datasets without manual intervention

**Key Requirements:**
- Compatible with automation scripts (Python, Bash, Nextflow, Airflow)
- Machine-readable error codes for error recovery
- Usage quotas and rate limits enforced per API key
- Code examples in documentation

---

### 7. 🚧 Monitor API Usage and Enforce Quotas

**As a** Developer  
**I want** clear messages when I reach usage limits  
**So that** I can design my application to respect service constraints

**Key Requirements:**
- Daily sequence quota: 1,000 sequences/24h per API key
- Per-minute rate limit: 100 requests/min per API key
- HTTP 429 "Too Many Requests" with error codes:
  - ERR_QUOTA_EXCEEDED
  - ERR_RATE_LIMIT_EXCEEDED
- Atomic enforcement under concurrent requests

**Status:** Free tier quotas defined; atomic enforcement TBD

---

### 8. ❌ Register, Rotate, and Revoke API Keys via Self-Service

**As a** Developer  
**I want to** securely manage my API keys  
**So that** I can ensure controlled access to the API

**Key Requirements:**
- Self-service portal or REST endpoints for key management
- Register new keys securely
- View list of active/revoked keys with metadata
- Rotate keys (invalidate old, generate new)
- Revoke keys (deactivate within 5 minutes)
- HTTPS/TLS 1.3 only

**Status:** Self-service key management not yet built

---

### 9. ✅ Receive Consistent Metadata in Every Prediction Response

**As a** Bioinformatics Researcher  
**I want** consistent metadata in every response  
**So that** I can track, audit, and reproduce results

**Key Requirements:**
- Required fields: processing_time_ms, sequence_length, api_version, id
- Accurate values per request (not cached)
- Both JSON and FASTA inputs return same metadata structure
- api_version included in error responses

---

### 10. ✅ Ensure Sequence Privacy and Stateless Processing

**As a** Researcher  
**I want** assurance that my sequences are not stored  
**So that** I can comply with institutional data privacy policies

**Key Requirements:**
- Fully in-memory processing
- No sequence data logged, stored, or persisted
- Audit logs contain only metadata (timestamp, user ID, sequence length, processing time)
- 30-day log retention with automatic deletion
- Privacy policy clearly documents stateless processing

---

### 11. ✅ Receive Fast Predictions at Scale for Large Datasets

**As a** Platform Developer  
**I want** high-throughput, low-latency predictions  
**So that** I can support scientific workflows without delays

**Key Requirements:**
- System-wide throughput: ≥12,750 sequences/second
- P95 latency: <50ms per sequence (up to 10,000 amino acids)
- Real-time performance monitoring and alerting
- Auto-scaling under load
- No GPU or special hardware required

---

### 12. ✅ Enforce Secure Data Transmission

**As a** Developer or Researcher  
**I want** all communication over encrypted HTTPS  
**So that** my submissions and results are secure in transit

**Key Requirements:**
- HTTPS with TLS 1.3 only
- HTTP connections rejected (not redirected)
- Auto-managed certificates (AWS ACM)
- Periodic security testing and compliance validation

---

### 13. 🚧 Reference API Version and Changelog in Responses and Documentation

**As a** Developer  
**I want** every response to include API version  
**So that** I can ensure compatibility and adjust to changes

**Key Requirements:**
- `api_version` field in all responses (success and error)
- Semantic versioning (e.g., v1.0.0)
- Dedicated changelog section in documentation
- Version sync between deployed code and docs (CI/CD enforced)

**Status:** api_version in responses; dedicated `/version` endpoint TBD

---

### 14. ✅ Understand Limitations and Acceptable Use

**As a** User (researcher or developer)  
**I want** clear documentation about service limitations  
**So that** I can ensure compliant usage

**Key Requirements:**
- Prominent disclaimers: no clinical/diagnostic use, no GDPR/HIPAA compliance
- Instructions: do not submit PII/PHI in sequence IDs or metadata
- Examples of proper (anonymous) and improper submissions
- "Acceptable Use and Limitations" section easily accessible
- Terms of Service with explicit research-only language

---

### 15. ✅ Integrate Predictions into Downstream Bioinformatics Tools

**As a** Bioinformatics Engineer  
**I want** easily parseable JSON output  
**So that** I can incorporate results into analysis pipelines

**Key Requirements:**
- Standard, well-structured JSON format
- Consistent output regardless of input format
- Explicit field types (numeric, string, null handling)
- Parsing examples in Python, R, bash/curl
- Schema changes versioned and documented

---

### 16. 🚧 Audit and Monitor Application Usage

**As a** Product Manager or Team Lead  
**I want** access to audit logs with usage metadata  
**So that** I can track adoption and troubleshoot issues

**Key Requirements:**
- Audit logs: timestamp, API key/user ID, sequence length, processing time
- No sequence content ever stored
- Searchable/filterable by API key, date range, status
- 30-day retention with automatic deletion
- Secure access controls (team/org admins only)

**Status:** CloudWatch logs present; admin query API TBD

---

### 17. ✅ Rely on Service Uptime and Robust Error Handling

**As a** Developer  
**I want** high uptime and meaningful error responses  
**So that** my applications can handle failures gracefully

**Key Requirements:**
- ≥99.5% uptime (rolling 30-day measurement)
- Well-formed error responses for all failures
- Distinguish user errors (4xx) from system errors (5xx)
- Automated alerting when uptime drops below threshold
- Self-healing and auto-scaling for rapid recovery
- HTTP 503 with clear message during temporary unavailability

---

## Summary

**Implementation Status:**
- ✅ **13 DONE** - Fully implemented
- 🚧 **3 PARTIAL** - Partially implemented (quotas, versioning endpoints, audit query API)
- ❌ **1 TODO** - Self-service API key management

**Covers:**
- API input/output (JSON, FASTA)
- Error handling and validation
- Security and privacy
- Performance and scalability
- Documentation and integration
- Key management and quotas
- Monitoring and compliance

---

## GitHub Issues for Remaining Work

**Open Issues:**
- [#67](https://github.com/kmesiab/concept-model-protein-classifier/issues/67) - Implement Atomic Rate Limiting and Quota Enforcement (Story #7)
- [#68](https://github.com/kmesiab/concept-model-protein-classifier/issues/68) - Add Dedicated /version and /changelog API Endpoints (Story #13)
- [#69](https://github.com/kmesiab/concept-model-protein-classifier/issues/69) - Build Admin Audit Log Query API (Story #16)
- [#70](https://github.com/kmesiab/concept-model-protein-classifier/issues/70) - Build Self-Service API Key Management Portal (Story #8)