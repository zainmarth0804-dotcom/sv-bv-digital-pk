VIDEOMART — FRONTEND PREVIEW

Open index.html in a modern browser. This is a static frontend demonstration only.

INCLUDED PRODUCT REQUIREMENTS
- Exactly 13 allowed categories: Science & Technology, Comedy, Travel & Events, Education, Entertainment, Film & Animation, Gaming, Music, Sports, Cars & Vehicles, Pets & Animals, How to & Style, Nonprofits & Activism.
- Maximum video length: 3 hours 50 minutes (13,800 seconds).
- Google OAuth and email sign-in concept. Production email verification should use randomly generated six-digit OTPs, one-time use, short expiry, resend throttling, attempt limits, and abuse monitoring. Do NOT preload 100 fixed OTP codes.
- Payment method required before purchase. Card BIN may identify the card-issuing country without showing a country selector; actual payment coverage depends on the chosen gateway and merchant eligibility.
- Example revenue split: 20% platform / 80% creator before separately calculated processor fees, taxes, refunds, chargebacks and FX costs.
- Purchase flow: unpublish listing after confirmed purchase and grant a buyer library entitlement. Do not promise deletion of a buyer's downloaded file or all copies. The requested “delete after download” rule cannot erase files already downloaded to a buyer's device. Design retention, backups, seller source retention and license terms carefully.
- Language roadmap: subtitles, translated metadata and optional AI dubbing / voice tracks. Coverage and quality depend on providers and supported languages.
- Originality: use video/audio perceptual fingerprints, duplicate checks, rights declarations and copyright complaint handling. No service can guarantee a video has never appeared on any platform worldwide.
- Background policy requirements: copyright, content moderation and appeals, seller verification, fraud/chargeback controls, privacy, security, refunds/disputes, tax, payout settlement and audit logs.

IMPORTANT LIMITATIONS
This is not a production application. Login, OTP, payments, card country detection, video upload/storage, moderation, copyright fingerprinting, translations/dubbing, downloads, seller payouts and databases are NOT connected. The demo purchase and seller totals are simulated. Client-side checks can be bypassed; repeat all checks on a trusted backend.

API SECRET SETUP
No Secret Store is available/opened by this preview environment. Do not paste API keys into this HTML file, README, browser JavaScript, or chat. Once you choose a hosting/backend provider, open its project dashboard and find Settings → Environment Variables / Secrets. Add secrets there and read them only from server-side functions. Suggested variable names:
GOOGLE_CLIENT_ID
GOOGLE_CLIENT_SECRET
EMAIL_PROVIDER_API_KEY
PAYMENT_PROVIDER_SECRET_KEY
VIDEO_STORAGE_ACCESS_KEY
VIDEO_STORAGE_SECRET_KEY
AI_MODERATION_API_KEY
AI_DUBBING_API_KEY

Use at least two server-side credentials for the first integration (for example, EMAIL_PROVIDER_API_KEY and PAYMENT_PROVIDER_SECRET_KEY), but never assume two keys are enough for the full platform. Use separate test and live keys, least-privilege scopes, rotation, and server-side access controls. Never store raw card numbers or CVVs; use payment-provider hosted checkout/tokenization.
