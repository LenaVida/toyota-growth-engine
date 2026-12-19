# Instagram Automation Plan

## Goal
Build an owner-authorized workflow for:
1. Publishing approved feed posts, carousels, and Reels.
2. Collecting permitted account/media insights and producing weekly reports.
3. Receiving comment webhooks, classifying comments, and drafting or sending policy-compliant replies.

## API configuration
Preferred starting route: official Instagram API with Instagram Login for the existing professional Instagram account, subject to current Meta product availability and account eligibility.

Request only the permissions needed for the enabled features:
- `instagram_business_basic` — account identity and media access.
- `instagram_business_content_publish` — publish eligible content.
- `instagram_business_manage_comments` — read and moderate comments, including replies.
- `instagram_business_manage_insights` — read supported account and media insights.

Permission names and availability must be confirmed in the live Meta App Dashboard before implementation. Do not request messaging permissions unless DM automation is separately approved.

## Required infrastructure
- Meta developer app with Instagram product and OAuth redirect URI.
- HTTPS backend endpoint for OAuth callback and webhook verification/events.
- Persistent encrypted token storage and token-refresh monitoring.
- Publicly reachable media hosting for publishing assets.
- Scheduled job runner for content queue and analytics reports.
- GitHub Actions for tests, linting, and controlled deployment; do not use GitHub Actions as the only production webhook server.

## GitHub Actions secrets (names only; never commit values)
- `META_APP_ID`
- `META_APP_SECRET`
- `INSTAGRAM_ACCESS_TOKEN` (prefer a server-side token store for production)
- `INSTAGRAM_USER_ID`
- `META_WEBHOOK_VERIFY_TOKEN`
- `APP_BASE_URL`

Do not put real values in repository files, issues, commit messages, screenshots, or chat messages. For production, use a dedicated secret manager / encrypted database rather than a manually maintained long-lived token in workflow variables.

## Safety and approval policy
- Publishing queue must support draft, scheduled, approved, published, and failed states.
- Initially require owner approval for every post. After reliable testing, owner may explicitly enable auto-publish for low-risk approved content categories.
- Never auto-publish if factual checks, rights checks, or media validation fail.
- Never invent specifications, availability, pricing, or safety claims.
- Replies must be constrained to approved FAQs and neutral responses. Escalate complaints, safety issues, legal matters, personal data, sponsorship inquiries, and uncertain questions.
- Avoid repetitive, spam-like, or unsolicited comments/replies.
- Keep an audit log of every API action and response.

## Phased rollout
1. Create Meta app and configure Instagram Login.
2. Add OAuth, obtain user-granted permissions, and verify account identity.
3. Implement insights read-only test.
4. Implement comment webhook and reply test on a controlled comment.
5. Implement media publishing test with an owner-approved test asset.
6. Enable scheduled publishing and weekly reporting after successful end-to-end tests.

## Important limits
A GitHub repository connection alone does not authorize Instagram access. The account owner must complete Meta login and grant permissions. Some permissions or webhook capabilities may require App Review / Advanced Access depending on the app mode and use case. API publishing requires media to be accessible to Meta and subject to current publishing limits and format rules.
