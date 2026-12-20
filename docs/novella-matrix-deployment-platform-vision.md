# NOVELLA MATRIX Deployment Platform — Product Vision and Architecture Notes

**Document status:** Planning baseline — 20 December 2026  
**Owner:** NOVELLA MATRIX  
**Education integration:** MASTER FREE CODES (MFC)  
**Future dashboard address:** https://dashboard.novellamatrix.org  
**Availability:** Not built, not launched, and not yet connected to MFC.

## 1. Product vision

NOVELLA MATRIX is intended to become a broad technology platform and infrastructure organisation. One planned service is a developer deployment platform that lets individuals, students, teams and organisations publish websites, applications and large project assets.

MFC is expected to be an early education and developer-community entry point. A learner should be able to build a project in MFC, connect or create a code repository, and choose a deployment action. When the NOVELLA MATRIX service is operational, that action will take the learner to the NOVELLA MATRIX dashboard:

`https://dashboard.novellamatrix.org`

The domain and dashboard are future targets, not current working services. Until they exist, MFC must not present a non-functional deploy link as an available service. A clearly marked "planned integration" state is appropriate.

## 2. Desired user journey

1. A learner signs into MFC.
2. The learner creates a project or connects an existing GitHub repository.
3. The learner chooses **Deploy with NOVELLA MATRIX**.
4. MFC securely passes an authorised project reference and a short-lived, one-time handoff code to the NOVELLA MATRIX dashboard.
5. NOVELLA MATRIX verifies the handoff, obtains the user's consent and repository permissions, and imports the project.
6. The user selects a deployment target, runtime, build settings, environment variables and storage options.
7. NOVELLA MATRIX builds, scans and deploys the project.
8. The user receives a deployment URL, logs, status, usage and rollback controls.

The handoff must not put access tokens, secrets or private environment variables in URL query parameters. Use a short-lived, single-use server-issued code, OAuth/OIDC or another reviewed secure handoff protocol, with state and redirect validation.

## 3. Large-file and 4 TB ambition

The founder has expressed an ambition for NOVELLA MATRIX to accept very large files, including a possible 4 TB scale. This is a product ambition and an architectural target for investigation, not a claim that the service currently accepts 4 TB files or that every plan will include such capacity.

A 4 TB upload is not a normal browser form upload and should not be routed through a single application server request. It requires a storage-first architecture:

- Direct-to-object-storage uploads using short-lived signed multipart upload URLs.
- Resumable upload sessions with chunk manifests and retry support.
- Client-side checksums and server-side integrity verification.
- Pause, resume, cancellation, expiry and abandoned-upload cleanup.
- Parallel chunk transfer with adaptive concurrency for unreliable mobile networks.
- Object versioning and lifecycle policies.
- Regional storage, replication and disaster-recovery planning.
- Range reads and CDN delivery for large downloadable objects.
- Per-user, per-project and per-organisation quotas, with explicit cost and retention policies.
- Malware scanning, file-type validation, archive-bomb protection and content moderation before public distribution.
- Audit logs, abuse detection, rate limits and secure access controls.

The maximum object size depends on the selected object-storage provider, multipart protocol, account configuration, region, plan, network conditions and commercial agreement. These limits must be verified against the chosen provider before publishing a maximum. A 4 TB capability may need staged rollout, enterprise agreements and separately priced storage/egress.

## 4. Separate source control from deployment storage

Git repositories and large deployment artifacts solve different problems.

**Source repositories** should store source code, small assets, history, branches, issues and reviews. Git LFS or external object storage may be used for selected large development assets, with documented quotas.

**Deployment artifact storage** should hold build outputs, static media, user uploads, release bundles and large files. Object storage is a better fit for multi-terabyte objects than putting them into ordinary Git history.

The deployment platform should link a repository commit to an immutable build artifact and deployment release. This gives repeatable builds, rollback, provenance and traceability without forcing huge binary files into Git.

## 5. Proposed platform architecture

### Control plane

- Dashboard and account management.
- Identity, organisation membership and role-based access.
- Project and repository connections.
- Build and deployment configuration.
- Billing, quotas, usage and audit records.
- Deployment history, logs, rollback and environment management.
- API gateway and service-to-service authorisation.

### Data plane

- Build workers isolated per job.
- Artifact registry and object storage.
- Multipart upload and download services.
- CDN and edge delivery.
- Runtime compute for supported application types.
- Secrets manager and encrypted environment configuration.
- Malware scanning and policy enforcement.
- Metrics, traces, logs and incident alerts.

### Security baseline

- OAuth/OIDC with least-privilege scopes and revocable grants.
- Never ask users to paste GitHub passwords.
- Keep provider tokens and secrets server-side, encrypted and access-controlled.
- Isolate build jobs and treat repository code as untrusted.
- Prevent SSRF, command injection, path traversal and cross-tenant access.
- Apply signed URLs with short expiries and narrow object permissions.
- Validate file names, MIME types, archive expansion and upload size.
- Enforce tenant quotas and resource budgets.
- Maintain audit trails and a tested incident-response process.

## 6. MFC integration and student protections

MFC should be the learning surface, not a place where students are exposed to infrastructure credentials.

- Students can learn, create projects and connect their own repositories.
- Staff can publish approved project templates and classroom deployment exercises.
- GitHub sign-in does not automatically grant MFC staff permissions.
- MFC staff permissions remain separate from NOVELLA MATRIX infrastructure roles.
- Student projects should have safe default quotas and private-by-default options where appropriate.
- Deployment sponsorships or free domains must have transparent eligibility, limits, renewal and acceptable-use terms.
- Minors' data, consent and school safeguarding obligations need dedicated legal and operational review before accounts are opened broadly.

## 7. Suggested delivery phases

1. **Product discovery:** define supported workloads, regions, user types, cost model, legal requirements and provider constraints.
2. **Small-file MVP:** static sites and modest build artifacts, with GitHub OAuth, preview deployments and clear quotas.
3. **Dashboard and APIs:** projects, teams, deployment history, logs, environment variables, rollback and audit events.
4. **Object-storage uploads:** multipart/resumable upload, checksums, range delivery, lifecycle rules and scanning.
5. **Large-file tiers:** benchmark and validate increasing object-size tiers; publish only verified limits.
6. **Enterprise scale:** evaluate multi-terabyte objects, replication, private networking, dedicated capacity, support agreements and cost controls.
7. **MFC integration:** secure handoff from MFC, student programme sponsorships, classroom templates and staff-managed learning resources.

## 8. Decisions still required

- Which cloud and object-storage providers will be used?
- Which regions and data-residency requirements apply?
- Which runtimes and frameworks will be supported first?
- Will 4 TB mean one object, one project total, one deployment artifact, or total account storage?
- What are the upload, storage, compute and egress pricing models?
- Which plans can use large-file capabilities?
- What retention, deletion, backup and disaster-recovery objectives are required?
- Which legal entity and domain ownership will operate the dashboard?

Do not promise a 4 TB limit publicly until these decisions are made and the complete upload, storage, security, billing and delivery path has passed load and recovery testing.

## 9. Relationship to AELIA AI

AELIA AI may later provide developer assistance across the ecosystem: explain build failures, summarise deployment logs, suggest safe configuration changes, generate documentation and guide students through debugging. AI actions that change production deployments must require clear user approval, permission checks and audit logging. The AI assistant should never expose secrets or execute untrusted repository code outside isolated build infrastructure.

## 10. Current implementation boundary

The MFC website currently represents the education and community experience. This document records the planned NOVELLA MATRIX deployment direction only. It does not create the dashboard, acquire the domain, provision object storage, accept uploads, or deploy applications. Those capabilities require separate product engineering, infrastructure provisioning, security review and operational ownership.
