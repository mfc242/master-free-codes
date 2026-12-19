# MASTER FREE CODES — Product roadmap

MASTER FREE CODES is an original, open-source learning ecosystem by NOVELLA MATRIX. The roadmap takes inspiration from effective patterns in free coding education, interactive practice, instructor-led courses, academic assessment, community projects and career development. It does not reuse third-party proprietary code, branding or course content.

## Phase 1 — Public web foundation (published)
- [x] Responsive public homepage and MFC identity
- [x] About, learning hub, features, market concept and comparison pages
- [x] Community hub with official social links
- [x] Class 001 — Introduction to HTML, with interactive quiz
- [x] Original MFC journal articles and editorial landing page
- [x] Staff publishing policy and contribution guide
- [x] Page-specific SEO metadata, canonical URLs and Open Graph artwork
- [x] XML sitemap and robots.txt
- [x] PWA manifest, install guide and service worker with limited offline caching
- [x] Temporary Vercel custom domain: masterfreecodes.aeliaai.org.ng
- [x] Public GitHub repository: mfc242/master-free-codes

## Phase 2 — Secure identity and school roles
- [ ] Provision managed PostgreSQL and define learner, staff, course and enrolment schemas
- [ ] Configure GitHub OAuth and secure session management
- [ ] Student email registration, sign-in and account recovery
- [ ] Staff GitHub sign-in with invitation/allowlist and manual approval
- [ ] Enforce student, instructor, editor, administrator and owner roles server-side
- [ ] Audit log for staff publishing and administrative actions
- [ ] Student dashboard, enrolment, progress and bookmarks
- [ ] Staff dashboard and permissions management

## Phase 3 — Interactive learning engine
- [ ] Course catalogue, modules, lessons and instructor pages
- [ ] Browser-based code editor and safe execution sandbox
- [ ] Interactive exercises, hints, automated tests and coding challenges
- [ ] Lesson progress, quizzes, assignments and instructor feedback
- [ ] Project submissions and learner portfolios
- [ ] Accessibility, mobile performance and learning analytics
- [ ] Verifiable achievement records; only claim external accreditation if formally established

## Phase 4 — Editorial and community operations
- [ ] Staff-only blog editor, drafts, review, scheduling and publishing
- [ ] Staff profile management and public instructor directory
- [ ] Student discussion spaces, moderation and reporting
- [ ] Mentors, events, cohorts and live teaching support
- [ ] Project gallery and open-source contribution pathways

## Phase 5 — MFC Market and career development
- [ ] Curated learning resources and reviewed developer tools
- [ ] Student project showcase and collaboration listings
- [ ] Internship, freelance and job opportunity listings
- [ ] Mentorship and portfolio review programmes
- [ ] Future seller accounts and payments only after security, legal and operational review

## Phase 6 — Physical school and multi-device ecosystem
- [ ] Staff identification and physical school operations
- [ ] Uniform badges, learner records and class registers
- [ ] Offline-friendly learning materials and device support
- [ ] Expand PWA icon assets and iOS install polish
- [ ] Evaluate native Android/iOS apps only when the PWA and learning platform are mature

## Security and integrity requirements
- Never trust client-provided roles; enforce permissions on the server.
- Staff approval must not be granted solely because a user has a GitHub account.
- Validate and rate-limit registration, authentication, submissions and publishing.
- Keep credentials in environment variables and never commit secrets.
- Protect learner records and restrict access by role.
- Run code submissions in an isolated sandbox with resource limits; never execute untrusted code in the main application process.
- Use original course materials or properly licensed resources and credit external references.
- Keep public pages accessible without exposing the staff workspace.
