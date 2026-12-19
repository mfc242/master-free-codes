# MASTER FREE CODES — Product roadmap

## Phase 1 — Public website and community foundation
- [x] Responsive public homepage
- [x] Learning paths and Class 001 preview
- [x] Roadmap and project showcase entry point
- [x] Journal and founder article links
- [x] WhatsApp, Discord, TikTok and GitHub links
- [x] Staff profile presentation and publishing policy
- [x] Open-source contribution guide

## Phase 2 — Secure accounts
- [ ] Provision managed PostgreSQL
- [ ] Configure GitHub OAuth and secure session management
- [ ] Student email registration and sign-in
- [ ] Staff GitHub sign-in with server-side allowlist/invitation approval
- [ ] Enforce roles in server routes and actions
- [ ] Student dashboard, enrolment and progress
- [ ] Staff dashboard and audit trail

## Phase 3 — Learning operations
- [ ] Lesson progress, bookmarks and quizzes
- [ ] Assignment submissions and instructor feedback
- [ ] Verifiable certificates
- [ ] Freemium access entitlements

## Phase 4 — Editorial and community
- [ ] Staff-only article editor and review workflow
- [ ] Staff profile management
- [ ] Project submissions and showcases
- [ ] Events, mentors and community directory

## Security
Never trust client-provided roles. Validate input on the server, rate-limit registration and sign-in, keep secrets in environment variables, and never expose student records in public pages or source control.