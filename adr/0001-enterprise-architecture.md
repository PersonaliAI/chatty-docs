# ADR 0001: Enterprise Architecture, Cryptographic Envelope, and Cloud-Native Deployment Contract

- **Status**: Accepted
- **Date**: 2026-11-29
- **Deciders**: `@PersonaliAI/core`, `@PersonaliAI/security`, `@PersonaliAI/infra`

---

## Context

Chatty evolved from a rapid single-tenant chatbot prototype into a multi-tenant enterprise AI customer support, omnichannel helpdesk, commerce, voice, and Model Context Protocol (MCP) platform. To meet enterprise procurement, security review, and cloud-native operational standards without sacrificing 5-minute open-source self-hostability, we needed to formalize five foundational architectural decisions:

1. Deployment topology across Docker Compose, Render, Railway, Google Cloud Run, and Kubernetes.
2. Encryption at rest and key rotation for customer BYOK LLM keys, OAuth tokens, and omnichannel secrets.
3. Asynchronous workload isolation (webhooks, campaigns, WooCommerce sync, event logging, and WebRTC voice).
4. Programmatic agent control plane authentication and scope model.
5. Supply-chain integrity, CI security gating, and licensing boundaries.

---

## Decisions

### 1. Managed-Supabase Dual-Container Default Contract (`DEPLOYMENT_PROFILE=managed_supabase`)
- **Decision**: The baseline deployment unit consists of two stateless, non-root containers — `chatty-api` (FastAPI / Uvicorn) and `chatty-frontend` (Next.js 16 standalone server) — backed by managed Supabase (PostgreSQL + `pgvector`, Row-Level Security, Auth/JWKS, Storage, and Realtime).
- **Rationale**: Eliminates self-managed stateful Postgres/Auth operational burden for 90%+ of adopters while ensuring identical container images run unmodified across Docker Compose, Render, Railway, Cloud Run, and Kubernetes (`deploy/helm/chatty/`).
- **Consequences**: Background Redis Streams automation workers (`webhook_worker`, `campaign_scheduler`, `event_log_worker`), WAHA WhatsApp bridge, and LiveKit Voice Worker (`Dockerfile.voice-worker`) are cleanly decoupled as opt-in profiles (`docker compose --profile automation`) and toggleable Helm chart components (`worker.enabled`, `voiceWorker.enabled`).

### 2. Versioned AES-256-GCM Secret Storage with Zero-Downtime Rotation
- **Decision**: All newly encrypted secrets in `backend/app/core/crypto.py` use authenticated **AES-256-GCM** with a 96-bit CSPRNG nonce and versioned prefix `v2:<base64url(nonce || ciphertext || tag)>`, deriving the 256-bit key via SHA-256 from `BYOK_ENCRYPTION_KEY`. Decryption fails closed on missing keys or tampered ciphertexts and transparently supports legacy Fernet (`gAAAA`) envelopes and key rotation via `BYOK_ENCRYPTION_PREVIOUS_KEYS`.
- **Rationale**: Satisfies enterprise cryptographic standards (AES-256 AEAD) and enables safe key rotation without invalidating existing customer BYOK keys or OAuth connections.

### 3. Defense-in-Depth Network & Webhook Security
- **Decision**:
  - Outbound HTTP fetches (website crawlers, Flow Builder webhook nodes, outbound developer webhooks) pass through `app/core/ssrf.py`, which performs pre-flight DNS resolution, blocks RFC 1918/loopback/link-local/cloud-metadata IP ranges, disables unsafe redirects, and pins TCP connections to the validated IP.
  - Outbound webhooks emit Standard Webhooks headers (`webhook-id`, `webhook-timestamp`, `webhook-signature: v1,<base64>`) alongside legacy `X-Chatty-Signature` for backward compatibility.
  - Inbound billing webhooks standardize on **Polar.sh** (`POST /webhook/polar`) while retaining legacy compatibility routes where needed.
  - Operational health separates container liveness (`/health`, `/health/live`) from dependency-verified readiness (`/ready`, `/readyz`, `/health/ready`) and authenticated deep diagnostics (`/health/deep`) + Prometheus metrics (`/metrics`, gated by `METRICS_TOKEN`).

### 4. Unified OAuth 2.0 PKCE & Scoped FastMCP Control Plane
- **Decision**: The 81-tool FastMCP server (`/mcp`) and Public API v1 share a single scope vocabulary (`chat`, `read`, `write`, `admin`) and opaque SHA-256-hashed token model (`chatty_sk_*` API keys and `chatty_oat_*` / `chatty_ort_*` OAuth 2.0 PKCE tokens). Dynamic Client Registration (RFC 7591) is fail-closed unless explicitly bootstrapped via `OAUTH_DCR_INITIAL_ACCESS_TOKEN`.
- **Rationale**: Eliminates scope drift between MCP and REST integrations and prevents unauthenticated public OAuth client spam.

### 5. Verifiable Software Supply Chain & Clean MIT Core Boundary
- **Decision**:
  - Every tagged release (`v*.*.*`) builds multi-arch (`linux/amd64`, `linux/arm64`) GHCR images, attaches CycloneDX SBOMs (`anchore/sbom-action`), and publishes SLSA build provenance attestations (`actions/attest-build-provenance`).
  - CI enforces pinned Gitleaks (`v8.24.2`), Ruff, Mypy, Bandit, blocking `pip-audit` & `npm audit --audit-level=high`, Hadolint, Trivy FS/IaC scans, Playwright deterministic checks, and full Compose boot verification.
  - Chatty core remains strictly **MIT** licensed; GPL-2.0 WordPress plugin code stays isolated in its independent submodule, proprietary `gsap` is removed, and optional LiveKit model weight licenses are explicitly disclosed in `THIRD_PARTY_LICENSES.md`.

---

## Consequences

- **Positive**: Enterprises can audit SBOMs, verify SLSA provenance, deploy via Helm with NetworkPolicies and External Secrets, rotate encryption keys without downtime, and pass GDPR/security questionnaires with verified documentation.
- **Trade-offs**: Stricter CI gates (blocking audits, SAST, container linting) increase discipline required on dependency updates; Dependabot across all ecosystems mitigates drift.
