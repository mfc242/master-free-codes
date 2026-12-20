# AELIA AI × MASTER FREE CODES — Integration Direction

**Status:** Product direction and phased proposal; not an implemented or launched integration.

## Ecosystem relationship

NOVELLA MATRIX is the parent organisation. AELIA AI is the wider AI research, engineering and product platform in the ecosystem. MASTER FREE CODES (MFC) is the technology-school initiative that can become an early education and developer-community environment for AELIA AI capabilities.

AELIA AI's long-term ambition is to become a leading AI platform with capable agents for broad useful work. The previously stated direction also includes a separate supporting AI system for collaboration, evaluation, backup inference and specialised reasoning. Planned AELIA AI areas include research and engineering, agents, automation, AI products, infrastructure, governance, security and enterprise services.

## MFC student and community assistant

A future AELIA AI assistant inside MFC should support learners and visitors with:

- Context-aware explanations of programming concepts and lesson material.
- Guided debugging: ask what the learner expected, inspect the error and explain the fix.
- Step-by-step project mentoring and code review.
- Study plans, practice questions, revision and progress reflection.
- Help navigating MFC classes, community rules, staff-published resources and opportunities.
- Clear boundaries around assessment integrity, privacy and safety.

The assistant should be useful on low-bandwidth mobile devices, disclose when it is an AI assistant, and avoid presenting uncertain output as verified instruction. Student data should be minimised and protected.

## Developer workspace direction

MFC and AELIA AI may grow a developer workspace inspired by familiar repository-hosting workflows. The proposed capabilities include:

- Create and manage personal repositories.
- Create organisations and organisation-owned repositories.
- README and file browsing, issues, pull requests or review workflows, and project collaboration.
- Connect a learner's GitHub account and import or link existing repositories.
- Staff-managed starter templates and classroom assignments.

This is a future product scope, not a current capability of the public MFC website. Repository creation requires a secure backend, provider OAuth, explicit scopes, ownership checks, abuse controls, quotas and audit logs. Do not collect GitHub passwords or store long-lived personal access tokens in browser code.

## Staff and student identity

- Students can register for learning and use student-facing tools.
- Staff can register or sign in through a verified process, including GitHub OAuth where appropriate.
- GitHub sign-in alone must not grant staff privileges.
- Staff publishing, profile management and school administration require server-side role checks and an approval process.
- Students must not gain access to staff-only publishing tools.

## MFC Students Developer Program

The proposed programme can sponsor selected learners with:

- Project mentorship and portfolio reviews.
- Open-source contribution opportunities.
- Selected free domain sponsorships for eligible student projects.
- Technical workshops and build challenges.
- Recognition for consistent learning and useful contributions.

The programme needs published eligibility criteria, an application and review process, sponsor/partner terms, domain ownership and renewal rules, acceptable-use policies, and a transparent selection process before benefits are promised.

## Suggested delivery phases

1. **Foundation:** student/staff identity, privacy policy, consent, secure sessions, role-based access and audit logging.
2. **Learning assistant:** lesson-aware Q&A, guided debugging, practice generation and human escalation/reporting.
3. **Developer workspace MVP:** connect GitHub, create/import repositories through OAuth, and create project workspaces.
4. **Organisation collaboration:** organisations, memberships, roles, repositories, issues and review workflows.
5. **Developer programme:** applications, staff review, mentorship, project showcases and sponsored-domain administration.
6. **AELIA AI platform integration:** model routing, specialised supporting AI, evaluation, fallback inference, observability and governance.

## Current implementation boundary

The current MFC public site is a static, installable learning website. The AI assistant, authenticated accounts, staff console, repository-hosting service, organisation management and sponsored-domain programme are not yet implemented. They must be built and tested as secure services before being advertised as available.
