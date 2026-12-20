# MFC Authentication, Verification and Community Publishing Specification

**Status:** Product specification — not implemented  
**Date:** 20 December 2026

## 1. Current implementation boundary

The public MFC site is a static website. There is no active registration service, user database attached to the project, OAuth callback, staff role system, author-follow graph, email subscription service or student project workspace. Do not display provider buttons as working until the backend and provider credentials are configured and tested.

The Vercel team has a Neon integration installed, but no Neon database project is attached to this MFC project. Resend access is available to the connected workspace, but no verified sending domain is currently registered. These are setup prerequisites, not completed integrations.

## 2. Authentication providers

### Google
Use Google OAuth 2.0 / OpenID Connect Authorization Code flow with PKCE. Validate issuer, audience, signature, nonce and state server-side. Request only the minimum scopes required.

### GitHub
Use GitHub OAuth App or GitHub App with a server-side callback, state validation and minimal scopes. A GitHub login proves control of an identity; it does not grant staff status or organisation ownership.

### Telegram
Use Telegram Login / OIDC only after registering the official application and configuring the authorised domain, redirect URI and server-side token verification. A Telegram username or client-supplied profile payload must never be trusted as proof of identity.

All providers should map to one internal MFC user record. Account linking must require proof of control of both identities to prevent account takeover.

## 3. Registration and verification flow

1. User chooses a supported provider or email-based registration.
2. Show links to the Privacy Policy, Cookie Policy, Terms & Conditions, Terms of Conduct and Code of Conduct.
3. Require separate, unchecked acknowledgements for Terms & Conditions and Terms of Conduct. The Code of Conduct acknowledgement should also be captured for community participation.
4. Collect any age and guardian-consent information required by the final safeguarding policy. Avoid collecting unnecessary sensitive data.
5. Verify email ownership with a single-use, short-lived token. Social provider verification is not a substitute for email ownership where email updates are requested.
6. Apply bot protection, rate limits, IP/device abuse signals and risk-based CAPTCHA or challenge.
7. Create the user with the default student/member role only.
8. Require staff approval and a separate role grant for staff accounts. No public self-service staff role selection.
9. Record policy version, timestamp, consent scope and source. Users must be able to withdraw optional email subscriptions separately from contractual acknowledgements.

## 4. Database model (initial proposal)

- users: id, display_name, normalized_email, email_verified_at, avatar_url, account_status, created_at, updated_at
- auth_identities: user_id, provider, provider_subject, provider_email, created_at; unique provider + provider_subject
- roles and user_roles: student, educator, editor, moderator, administrator; privileged roles granted only by authorised staff
- policy_versions: policy_key, version, effective_at, document_url, checksum
- policy_acceptances: user_id, policy_version_id, accepted_at, source, acceptance_type
- email_preferences: user_id, category, enabled, confirmed_at, updated_at
- authors: user_id, biography, public_slug, avatar, profile_visibility
- follows: follower_user_id, followed_user_id, created_at; unique pair and no self-follow
- posts: author_id, title, slug, body, excerpt, status, published_at, created_at, updated_at
- post_media: post_id, url, alt_text, position, mime_type
- post_tags: post_id, tag
- post_reactions and post_comments: user-generated interactions with moderation and abuse controls
- notifications: recipient_id, actor_id, event_type, resource_id, read_at, created_at
- moderation_reports and moderation_actions: evidence references, status, reviewer, decision and audit history
- projects: owner_id, title, slug, visibility, repository_url, created_at
- project_policy_acceptances: project_id, user_id, policy_version_id, accepted_at

Store consent to optional email updates separately from accepting service terms. A user should be able to unsubscribe from author activity emails without invalidating the service agreement.

## 5. Project creation acknowledgement

Before creating a project, show the applicable project terms and acceptable-use rules. Require an unchecked acknowledgement that the user has rights to the submitted code/assets, will not upload malicious or unlawful content, and accepts the project storage, visibility, quota and deletion rules. Record the exact version accepted. Do not ask for blanket acceptance of unrelated privacy or cookie policies in this project action.

## 6. Student posts and staff publishing

Students may publish community posts only after authenticated accounts, moderation tools, reporting, rate limits and abuse controls are implemented. Student posts must not grant access to staff-only editorial publishing, school announcements or staff profiles.

Staff-authored official articles should have a reviewed publishing workflow and verified staff roles. Each article should support author profile links, author article archives, follow/unfollow, optional email updates, tags/hashtags, a search description, a social image, at least two meaningful article images with alt text, and related articles.

The 1,500-word article limit should be enforced in the editor and on the server. The first sentence can be used as a fallback excerpt when the author does not provide a description. If an article has a hero image, use it for Open Graph; otherwise use an MFC-owned default social image.

## 7. Article and social metadata

Every public profile, post, article and policy URL needs its own title, description, canonical URL and social metadata. Social images should be absolute HTTPS URLs, publicly accessible without authentication, and preferably PNG or JPEG (1200×630 is the standard target). Add image alt text. Validate with platform sharing debuggers after deployment and request a recrawl where supported.

## 8. Resend email workflows

Use Resend for verification, passwordless links if selected, security notifications, followed-author updates and explicit newsletter subscriptions. Require a verified sending domain, SPF, DKIM and DMARC before production sending. Use signed unsubscribe links, per-category preferences, bounce/complaint suppression and rate limits. Never send author activity emails without a user opt-in.

## 9. Neon and infrastructure

Create and attach a Neon Postgres project to the MFC Vercel project before enabling persistent user accounts. Use separate development/preview/production databases or branches, least-privilege credentials, pooled connections where appropriate, encrypted secrets, schema migrations and backups. Never commit database URLs or provider secrets.

## 10. Verification layers

- Email ownership verification.
- Google/GitHub/Telegram identity-provider verification.
- Bot protection and rate limiting at signup and login.
- Risk-based CAPTCHA or challenge after suspicious activity.
- Optional staff-reviewed identity/affiliation verification for educators and staff.
- Stronger MFA for staff and administrators.
- Audit logs and alerts for privileged changes.
- Age-appropriate consent and safeguarding controls for student accounts.

Do not require government identity documents for ordinary student signup unless a documented legal or safety need exists. Collect the least data necessary.

## 11. Release checklist

Do not enable signup until provider applications and callback URLs are configured, Neon is attached, email domain authentication is verified, terms are legally reviewed, consent logging works, staff roles are locked down, account recovery is tested, rate limits and bot protection are enabled, and the privacy/data-retention process is approved.
