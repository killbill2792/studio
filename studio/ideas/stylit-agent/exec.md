# Exec: Stylit Agent
Vision version: v3, date: 2027-01-01

Status: proposed until this Studio revision is owner-merged and a task is explicitly released. No live/paid services or app release without separate owner go-live approval.

## Vision
Stylit is one proactive, image-first AI fashion agent for Gen Z. **The single Stylist screen** replaces Shop; there are no new primary screens or Spaces. The hero shows the user wearing the current look. The floating **Current Outfit** panel has real item thumbnails, brand and remove controls; the hero has bookmark, share and “Why this works.” A slide-up/down **AI Stylist** sheet shows the latest short exchange and tappable inline cards; a slim chat bar grows only while typing.

**Exactly four chips**, all on the AI Stylist sheet: **Today's look, Style my closet, Find & buy, Elevate.** No Mix & Match, More Looks, Color Analysis or Style Advice chips. Elevate suggestions appear only when a real look is on screen. There are **no separate chip workflows** for styling combinations, colors or advice.

**“Style this” is a contextual action, not a chip or workflow.** Tap any Current Outfit thumbnail, closet item or Shop product and choose **Style this / Fit for you / Buy**. Asking “what goes with my black jeans?” in chat runs the same pairing action: one inline card with **2–3 pairings**, using closet items first and catalog items only to fill gaps, with Try On **only when a current look is on screen**, Buy and Send to Pod. No size until the user expresses interest.

Questions such as “what colors suit me?” or requests for style advice are answered in the **same chat** using existing color analysis, style fingerprint and Fit Profile. For an interested item, a **Fit for you** card gives supported size, color swatches/skin-tone verdict and one honest face/body suitability line. Never invent a size or a look-level score. **“Why this works”** gives the supported full look explanation.

**One continuous chat per user for all days**, backed by existing `chat_conversations` / `chat_messages`. The full timeline is **not shown by default**; the three-dot menu contains only **History** and **Saved looks & Pods**. History scrolls across days with dividers and tappable cards, restores chosen looks to the hero and expands cards full-screen *within the Stylist screen*. Shop searches appear as inline swipe cards (photo, brand, price, Try On, Buy, **See all N**), not a new Shop page.

**Style my closet** requires 3–4 clothing photos and a full-body profile image; generation starts immediately. The server planner picks three looks (closet, elevated, makeover) and routes composite garment images through the PR #4 gated Nano Banana try-on only. A style question during generation is optional. Each look is selectable and can be sent to Pod; **More** appears **on the three-looks card** to request another set through the same WF2 picker and PR #4 route, never as a chip.

The Stylist can offer **“I like this. Want a quick vote? I'd go Global.”** once per real look. An inline Pod-ready card pre-fills current image, title, Global, 15 minutes; Edit occurs inline and **only Go live** creates a real Pod. Live votes, invites, guest links and recaps reuse existing Pods. A No suppresses future offers for that look; no invented style score.

With opt-in, the app backend schedules tomorrow's look for eligible recently active users at 9 PM local time via Supabase hourly jobs and short per-user Vercel work, using closet, approved calendar event and test-only weather; the ready look appears in the hero and can notify by text-only Expo push. No external bot. The agent also proactively says **“I found this”** once after a shoppable look or responds to shopping requests; merchant Buy opens a verified store URL, not checkout.

**No new application database tables.** All Stylist interactions, cards and event/dedupe metadata go in the **one existing chat conversation** and its messages (additive column/index/RLS changes are allowed). Use existing `profiles`, `user_style_profile`, `try_on_history`, `saved_fits`, `pods`, `notifications`, `user_events` and per-user protected Storage paths as appropriate. Never create `closet_items`, `tomorrow_looks`, `buy_intents` or a separate History table. No code outside MVPStyli; this Studio PR is plans only.

## Why this matters
Pods are the core shared validation. Reuse color season, Fit Profile, rule-based Fit Check, style fingerprint/twins, StyleVault, existing garment catalog and current try-on. Replace paid web discovery with the global catalog design below; no separate bots or paid search/model clients.

## Global Fashion Discovery — proposed v3 scope
STYLIT serves **US consumers** and keeps US fashion alongside genuine international fashion. Start with verified US, Japanese, Korean, Indian and European retailers. Pilot 3–5 approved retailers in each seed market (US/Japan/South Korea/India first, Europe as coverage allows); target 20 verified brands per market (100 total) only after measured quality and permission checks. Origin/style are ranking signals, not reasons to hide US clothes.

**Zero paid discovery API dependency:** remove SerpAPI/Google paid-search execution from active discovery, with no paid fallback even when results are empty, including automatic suggestions and More. Discover and refresh products from permitted merchant catalogs, Shopify/WooCommerce storefront APIs, product feeds, sitemaps and structured product metadata. Registered marketplace or affiliate feeds only where allowed and approved, with separate approval for tracked links. Never bypass access blocks, pay for scraping, or purchase new infrastructure automatically. Existing hosting/database quotas are finite; stop at configured caps.

Search a shared, indexed canonical garment catalog. Before considering real persistence, verify the existing `garments` / `garment_sizes` schema, provenance, ownership and RLS in the approved TEST environment. Add only approved nullable metadata/index/policy changes; no new application tables or legacy `products` assumption, no external media deletion as user data. Offline fixtures precede any live ingestion. Keep imports server-owned, idempotent and separate from curated/user-owned records.

Each shoppable result must have a verified retailer product URL, evidence it can be purchased/delivered in the US, and current availability evidence; unknown or unavailable US shipping/stock must not have an enabled Buy action. Preserve original currency/price; display USD for US-priced items or timestamped approved conversion plus original, with duties/shipping uncertainty identified. Never infer country of manufacture, shipping, size or stock. Front/back/detail/model photography must belong to the same product and variant; preserve multiple authorized original photos when offered, no AI-generated or unrelated gallery views. For the existing cutout board prefer genuine product-only photos; no automatic try-on. Retain native-language titles and Unicode search (Japanese/Korean/etc.), US and global results, region/style/price/category preferences, existing personalization and four-chip UI. Cross-market fashion inspiration can be labelled not shoppable; verified US-available alternatives are preferred. No new primary screen.

**Gates:** the Studio owner merges this proposed revision and explicitly releases the first scoped task before any MVPStyli implementation. A separate owner approval is required for TEST migration, bounded live source validation, scheduling, deployment, TestFlight/EAS release and production. Keep the connected Supabase account unchanged and use the approved TEST identity only; deployment/release proof must match the exact approved commit. Pending MVPStyli PRs #4 and #6 remain independently scoped; never edit protected PR #4 files or bypass try-on/credit gates. Reconcile their vision-version declarations with owner-approved scope; do not silently mark them approved or merged.

## Out of scope
Spaces, extra primary screens, separate chat threads or pages, independent pairing/color/advice workflows, new database tables, autonomous checkout, paid/live APIs, app-store deployment, push activation, secrets and affiliate links without owner go-live approval.

## Open questions
Owner reference screenshot and Thanmayi Figma from Trello tz4sewiZ must be obtained for precise visual sign-off. TEST identity pins, PR #4 merge plus migrations, provider rates, permissions, time zone and production eligibility must be checked before enabling services.

## Change rule
This is the ONLY current vision. Prior v1 and v2 are SUPERSEDED in `archive/`; coding chats **never read `archive/`**. Any future owner-approved vision change receives a new version/date and archives the previous complete text.
