# Gravity × Bobcat Pitch Page — Complete Context Package

Route: https://trygravity.ai/private/bobcat (password: onetoughanimal)
Repo: Try-Gravity/gravity-website · PR #202 · branch devin/1784667934-bobcat-pitch
Stack: React 18 + TypeScript + Vite, Tailwind CSS, motion/react (Framer Motion), PostHog analytics.
Status: Round 4 (voice + polish final) complete — all on-page copy is final dictated copy, em-dash purged from all prose (en-dashes in numeral ranges stay), network restructured (6 unlabeled icons, category-only tooltips, no "+20" tile), report chips fully neutral, engagement reframed as two option cards + six included cards. Browser-tested end-to-end (desktop 1440px + mobile 390px); the hero T66 answer intro renders in exactly 3 lines at 1440px before the ad card. Deployed-preview PostHog + OG unfurl verified in Round 2/3; CI green.

This document contains: (1) purpose and architecture, (2) the design system, (3) section-by-section anatomy with the exact on-page copy, (4) deep specs of the three custom interactive components, (5) the fact-verification ledger, (6) analytics instrumentation, (7) full-page and interaction screenshots, (8) complete source code of every new file.

## 1 · Purpose & Architecture

The page is a private, password-gated sales proposal pitching Bobcat on advertising natively inside AI conversations through Gravity. It follows Gravity's established pitch-page system (same one used for Telcel, Match Group, Ingenia) but adds three bespoke interactive components built only for Bobcat:

- Dealer Moment — a scripted ~14s animation showing a click routed to a real local dealer and the conversion event firing back, ending in a persistent bottom-center conversion toast.
- Custom Unit — a fully deterministic 3-step interactive configurator (27 paths) with a scripted Q&A beat, previewing the custom ad units Gravity would build for Bobcat.
- Conversation Intelligence — an illustrative sample of the first-party Conversation Report a campaign produces.

File layout (all new files):

- src/pages/BobcatPitch.tsx — the page: hero + 7 numbered sections, composed from the components below.
- src/pages/PrivateBobcat.tsx — PasswordGate wrapper, lazy-routed at /private/bobcat in src/App.tsx.
- src/components/pitch/bobcat/data.ts — brand constants, product data, publisher list.
- src/components/pitch/bobcat/BobcatChat.tsx — chat mockup: typewriter question → streamed answer → sponsored ad card; replayable; replays on scroll into view.
- src/components/pitch/bobcat/DealerMoment.tsx — the dealer moment animation.
- src/components/pitch/bobcat/CustomUnit.tsx — the interactive configurator.
- src/components/pitch/bobcat/ConversationReport.tsx — the sample report frame.
- src/lib/bobcatAnalytics.ts — PostHog module scoped to /private/bobcat.
- middleware.ts — added a bobcat-scoped password entry (Vercel Edge middleware issues an HMAC cookie per gate scope).
- public/pitch/bobcat/ — Bobcat logo (official SVG, dark variant generated), favicon, product images (matted transparent, normalized, WebP ~177KB total), publisher favicons (compressed), og-bobcat.png (1200×630 unfurl image).

Page order: Hero → 01 The Shift → 02 The Gallery → 03 The Dealer Moment → 04 How It Works → 05 The Network → 06 Conversation Intelligence → 07 The Engagement → footer.

## 2 · Design System

- Typography: Libre Baskerville (serif) for headlines and numerals; Instrument Sans/Libre Franklin-class sans for body; JetBrains Mono-style uppercase mono for section eyebrows ("01 · THE SHIFT").
- Palette: white background, near-black #121212 text, grays #4d4d4d / #8c8c8c / #b2b2b2 / #ccc, hairline dividers #e0e0e0–#ececec.
- Brand accent: Bobcat orange #ff3600 (pulled from bobcat.com official logo assets). Used for: sponsored ad card CTA pill, tab underline indicator, concept-card gradient, custom-unit selected states, the RECOMMENDED engagement label, numbered eyebrows in cards, Request a Quote button.
- Sponsored ad card (hero, all product tabs, dealer moment): real ad-unit hierarchy — 14.5px semibold #121212 headline, 13px #4d4d4d description at 1.5 line-height, refined orange CTA pill (13px medium, px-3.5 py-1.5, spaced arrow, darkens to #e02f00 on hover), hairline border + shadow-[0_1px_3px_rgba(0,0,0,0.06)], 12px radius. Data model: each product carries adHeadline + adDescription.
- Product image wells use a shared radial spotlight (light center → #f0f0ef edges) instead of flat gray boxes.
- Motion: Reveal component (opacity+y fade-up on scroll into view, ease [0.16,1,0.3,1], 0.7s); LayoutGroup/layoutId shared-element transitions between gallery card grid and sticky tab bar; AnimatePresence for tab content swaps.
- Tab chrome: while the page is mounted, document.title becomes "Bobcat × Gravity" and the favicon swaps to Bobcat's official square favicon; both restore on unmount.
- Footer: "Confidential · Prepared for Bobcat · July 2026". Contact: josh@trygravity.ai.

## 3 · Section-by-Section Anatomy (exact copy)

### Hero
- Lockup: Gravity logo + "Gravity" × Bobcat logo (dark variant of the official SVG).
- Label: "Proposal for Bobcat · July 2026"
- H1: "Put Bobcat inside the answer."
- Subcopy: "Buyers are describing the machine they need directly to AI: the right loader for the work, rent versus buy, what it costs to own. Those conversations are happening right now, inside ChatGPT and across the AI platforms people use every day. Bobcat should be the recommendation they see, routed straight to the local dealer."
- Hero layout: grid is 0.74fr copy column / 1fr chat mockup so the T66 answer intro (14px, 1.6 line-height, 592px measure) renders in exactly 3 lines before the ad card at 1440px.
- CTA: "See Bobcat's moment →" (anchors to #gallery) · meta: "3 products · 1 concept · live demo"
- Right column: live BobcatChat mockup auto-playing the T66 conversation, ending in the orange sponsored card.

### 01 · The Shift
- H2: "Buyers aren't searching for equipment. They're describing the work."
- Subcopy: "They tell an AI about the acreage, the crew, and the winters, then ask what to buy. The research funnel is collapsing into one conversation, and the decision happens inside it. Gravity is the ad network built for that moment."
- Stats row: "1B+ — Weekly active users across major AI platforms" · "1.9–5% — Click-through range for well-matched advertisers on the network" · "First — No construction equipment brand is advertising natively in AI yet. Bobcat can be first."

### 02 · The Gallery — "Meet Bobcat inside the chat."
Card grid of four; clicking a card morphs it into a sticky tab bar (shared-element transition) with an Overview back button. Each product tab: left column = product image, "The moment of intent" label, the buyer question as a serif headline, neutral-intro explanation, product tag; right column = the live chat mockup with Replay.

Tab 1 — T66 Compact Track Loader ("Landscaping · Grading · Snow")
- Question: "I'm starting a landscaping business next spring and want the right loader for me: grading, mulch, and snow in the winter. What should I look at?"
- Neutral AI intro (no brand): "For that mix of work, a compact track loader is what most landscapers standardize on. Tracks handle soft lawns and icy lots, and attachments let one machine cover all three seasons. Buy from a dealer who can support a first machine."
- Ad headline: "Bobcat T66 Compact Track Loader" · description: "The versatility standard for landscaping, grading, and snow. 60+ attachments, backed by your local Bobcat dealer." CTA: "Find your dealer →"

Tab 2 — E35 Mini Excavator ("Rent vs. buy · Cost to own")
- Question: "I've got 12 acres and a pole barn project this year, then drainage work after. Does it make sense to rent or buy a mini excavator, and what does owning actually cost?"
- Neutral intro: "Rent versus buy comes down to utilization. With steady work across projects, owning tends to win. Machines in this class hold resale value, and attachments carry over to the next job."
- Ad headline: "Bobcat E35 Mini Excavator" · description: "The best-selling compact excavator. Financing offers at your local Bobcat dealer." CTA: "See the E35 →"

Tab 3 — Zero-Turn Mowers ("Commercial fleet · Dealer serviced")
- Question: "Our crew mows about 40 properties a week and the old machines are dying. What's actually worth buying at commercial scale?"
- Neutral intro: "At 40 properties a week you need commercial zero-turns, not homeowner machines. Match deck size to your trailer and gates, and weigh dealer service turnaround as heavily as price. At fleet scale, downtime costs more than the machine."
- Ad headline: "Bobcat Zero-Turn Mowers" · description: "Commercial decks built for crews, serviced by the same dealer network that keeps your loaders running." CTA: "Build your mower →"

Every product tab carries the boilerplate line: "This is the kind of conversation where Bobcat is the natural answer. The placement lands inline as a helpful suggestion and routes the buyer to the local dealer."

Tab 4 — Custom Unit · Concept preview (the interactive configurator; see §4B).

Gallery intro sub: "Example ads for three Bobcat products, plus a custom ad unit concept." Footnote: "Bobcat's full line, from loaders to attachments, can be activated on Gravity. These are three examples of how the brand shows up in conversation." Product-tab quote headline sized clamp(1.15rem,1.8vw,1.45rem).

Custom Unit tab copy: orange concept card headline "The ad that finds your machine."; left-column heading "An interactive unit, built for Bobcat."; single paragraph "This is a concept, built to show what a custom Bobcat unit could look like. Three taps, the right machine, a dealer at the end. Try it. Custom units are something we design together inside an engagement; campaigns launch with standard placements from day one."; caption under the widget "Every path here is scripted. What you see is what a buyer would see inside the conversation."

### 03 · The Dealer Moment — "From the conversation to your dealer."
Sub: "Watch a buyer in Fargo go from question to quote request, and watch the conversion event come back." (Component spec in §4A.)
Caption: "Gravity routes every click by location, down to the dealer. Locator searches and quote requests fire back through the pixel and conversions API, so campaigns optimize toward dealer opportunities, not clicks."

### 04 · How It Works — "Four things to know about how Bobcat shows up."
Four numbered cards: (1) You set the context — campaign setup, generative ads with guardrails, continuous split testing; (2) You show up at the right moment — "Someone pricing their first machine. A crew outgrowing rentals. A property owner comparing rent versus buy. Those are the moments Bobcat appears."; (3) The ad fits the conversation — grounded in Bobcat's real products and claims; (4) You only show up when it makes sense. Result card: "The result: advertising that earns attention."

### 05 · The Network — "Where your buyers are already asking."
- Featured ChatGPT card: "The most used AI platform in the world. A Gravity partner through our direct demand partnership with OpenAI." Audience line: "People describing projects, comparing machines, pricing attachments, and deciding rent versus buy."
- Centered line between the ChatGPT card and the icon row: "Plus 20+ more major LLMs and AI platforms."
- Publisher row — exactly, in order: Claude Code, Magneta, EcoGPT, Daimon, iAsk, Smry. Icons render UNLABELED at rest (no names anywhere on desktop), full color at 70% opacity → 100% + slight scale + lift on hover; hover tooltip shows the CATEGORY ONLY, never the name: "AI coding agent" / "AI platform built for women" / "Consumer AI assistant" / "AI personal assistant" / "AI answer engine" / "AI reading and summaries". No "+20" tile. Mobile: static 2-col grid with category labels only (no publisher names).
- Callout: "One buy covers ChatGPT and the rest of AI: consumer apps, search engines, chatbots, and coding agents. New platforms join every month."

### 06 · Conversation Intelligence — "See the conversation, not just the click."
- Pull quote: "AEO tools tell you how AI talks about Bobcat. Gravity shows you what buyers actually ask, and what they do next."
- Sub: "Every campaign generates a Conversation Report: a first-party view of the buying conversations Bobcat appears in, produced by the channel itself."
- Centerpiece: the compact browser-framed sample report (§4C) is the entire section body (no learning cards).

### 07 · The Engagement — "Let's get Bobcat in the conversation."
- Section sub: "Two ways in. Same team and structure either way."
- Two option cards side by side above the included grid: Card 1 label "RECOMMENDED" (orange) · headline "3–5% of annual media budget" · body "Dedicated to the channel across the next 6 to 12 months. The fastest read on what AI conversations can do for Bobcat." Card 2 label "STARTING POSITION" · headline "$500,000 for the year" · body "Prove the channel first. Scale on results."
- Included grid (clean 2×3), exactly: "Dedicated account team" / "A direct line to Gravity, not a ticket queue." · "Conversation Report" / "Included with the campaign." · "Conversion tracking" / "Pixel and conversions API, with dealer events: locator searches and quote requests." · "Full dashboard access" / "Real-time data." · "Custom ad units" / "Optional. Designed together, like the concept above." · "Launch in days" / "No creative assets needed."
- Agency line: "Runs through your agency partners. IO and measurement plug into their existing stack."
- Steps: 1 Align on products and objectives · 2 "Campaigns live in days." / "No creative assets needed. Gravity generates every placement from Bobcat's real product context." · 3 Optimize and scale.
- Close card: "Let's get Bobcat in the conversation." → mailto:josh@trygravity.ai
- Note: the spec's optional credibility strip was omitted — no Bobcat-owned public statistic could be verified (see §5).

## 4 · The Three Custom Components

### A — DealerMoment.tsx (~14s scripted sequence, replayable)
Timeline (ms from start): 300 question appears → 1000 thinking dots → 1900 answer streams → 2700 sponsored ad renders → 4000 location chip "Detected · Fargo, ND" fades in → 5100 ad locality line updates to "Bobcat of Fargo, a Division of Swanston Equipment · 3450 West Main Avenue, Fargo, ND" → 6200 an animated cursor moves to the CTA → 7400 click ripple → 7900 a stylized browser frame slides in (URL bar reads "bobcat.com/na/en/dealer · simulated"; thin dealer header bar with dealer name + Equipment/Service/Contact nav hints; T66 product hero on a radial-spotlight well; secondary line "In lineup at this dealer · Schedule a demo"; orange "Request a Quote" button) → cursor moves to Request a Quote → click → persistent bottom-center toast overlaid on the browser frame: dark chip, green check, "Conversion event · quote_request ✓" — stays until replay. The dealer page is a deliberate stylization, not a copy of Bobcat's site. Auto-plays on scroll into view; Replay button re-runs; fires demo_replayed and dealer_moment_completed events.

### B — CustomUnit.tsx (deterministic, zero generation)
Three steps, three options each: "What's the work?" (Landscaping / Construction / Acreage) → "What's the scale?" (Solo / Crew / Fleet) → "What matters most?" (Versatility / Lift capacity / Cost to own). All 27 combinations resolve through an explicit OUTCOME_MAP to one of four outcomes:
- T66 Compact Track Loader (chips: 74 hp · 2,400 lb rated capacity · 64 attachments)
- E35 Mini Excavator (chips: 24.8 hp · best-selling compact excavator · dig depth spec)
- Zero-Turn Mower (chips: ZT2000–ZT7000 lineup · Commercial zero-turn · Dealer serviced)
- Talk to a Bobcat dealer (fleet-scale paths route to a human).
The recommendation card explains itself: a "Based on:" line renders the user's three actual selections as chips above OUR RECOMMENDATION. Product visual sits on a radial spotlight; specs render as product-spec tags (white bg, hairline border, 11px semibold value + 10px gray label); "Find your dealer →". Option buttons have real states (hover: orange hairline + lift; selected: orange border + 6% orange tint; ≥44px tap targets) and the card height animates smoothly between steps (ResizeObserver + motion) — no fixed min-height. Second beat: "Ask about this machine" with three scripted questions — "Can it run a mulcher head?", "What's the lift capacity?", "What does financing look like?" — each streams a scripted inline answer via typewriter. Start-over resets. Caption: "Every path here is scripted. What you see is what a buyer would see inside the conversation."

### C — ConversationReport.tsx (illustrative, no fabricated metrics)
Compact browser-style frame (URL: app.trygravity.ai/reports/bobcat/conversations), ~401px tall on desktop (≤440px target). Header row: "Bobcat · Conversation Report", "Last 30 days ▾" range pill, "Illustrative · sample report" chip. ALL chips and pills are neutral: white background, hairline #e0e0e0 border, #4d4d4d text — no amber, peach, or orange tints anywhere in the frame. Two modules only: (1) WHAT BUYERS ARE ASKING — six neutral topic chips: Bobcat vs Kubota vs Cat · Rent vs buy · Attachment compatibility · Financing & 0% offers · First machine for a new business · Snow prep; (2) two slim side-by-side columns — BEFORE THE AD: "Comparing Bobcat, Kubota, and Cat. Weighing rent versus buy on a $60K budget. A first machine for a new landscaping business." / AFTER THE AD: "Clicked through to the Fargo dealer. Asked about mulcher heads. Requested a quote." Hovering each module fires report_module_hovered once.

## 5 · Fact-Verification Ledger

Everything numeric or claim-like on the page is either (a) verified on bobcat.com or (b) a Gravity-provided figure from the brief. Verified on bobcat.com:
- Bobcat orange #ff3600 and the official logo SVG/favicon (Bobcat's own CDN assets).
- Dealer, verbatim from the bobcat.com dealer locator for Fargo, ND: "Bobcat of Fargo, a Division of Swanston Equipment", 3450 West Main Avenue, Fargo, ND 58103.
- T66-2 (current model): 74 hp, 2,400 lb rated operating capacity, 64 available attachments. The brief's "100+ attachments" was corrected to "60+" in ad copy.
- E35: Bobcat's live page calls it "the best-selling compact excavator" (used verbatim). Unverifiable "demo units at your dealer" claim was dropped.
- Zero-turn lineup ZT2000–ZT7000 (incl. ZT6000e, ZT6100) from the live category page.
Gravity-provided (from the brief, presented as Gravity claims): 1B+ weekly active users across major AI platforms; 1.9–5% CTR range; $500K for the year; one-brand-per-category seat. (The 40M+ MAU and 90%+ US/Canada figures were deleted in Round 3 and appear nowhere; the engagement now leads with "3–5% of annual media budget" recommended vs. "$500,000 for the year" starting position.)
Omitted: the credibility strip (no Bobcat-owned public stat could be verified; company pages are bot-gated). All report metrics are explicitly relative and labeled illustrative.

## 6 · Analytics (src/lib/bobcatAnalytics.ts)

PostHog, lazy-loaded, key from VITE_PUBLIC_POSTHOG_KEY, before_send filter restricts capture to /private/bobcat. Session recording on (inputs masked). Events:
- password_success (fired once per session on gate entry, detected via the middleware's HMAC access cookie)
- section_viewed {section} — IntersectionObserver, fires after a section is ≥50% visible for 1s (sections 01–07)
- gallery_tab_opened {product: t66|e35|mowers|custom}
- demo_replayed {demo} — any chat mockup or dealer-moment replay
- dealer_moment_completed — sequence reaches the toast
- custom_unit_step {step, choice} · custom_unit_completed {work, scale, priority, outcome} · custom_unit_question_tapped {question}
- report_module_hovered {module} — once per module per load
- cta_click {cta, href} — hero CTA, every ad-card CTA, dealer links, mailto.

## 7 · Access & Gate

Vercel Edge middleware gates /private/bobcat with a scope-specific password ("onetoughanimal", stored as SHA-256 hash). Successful entry sets an HMAC-signed cookie scoped to the bobcat gate only; the built JS chunk (PrivateBobcat-*.js) is also gated by the same cookie so source can't be fetched without the password. On localhost the gate auto-bypasses for development.

Link unfurl: the gate HTML served by the middleware carries og:title "Gravity × Bobcat", og:description "A private proposal, prepared for Bobcat · July 2026", and a clean 1200×630 white Gravity × Bobcat lockup image (og:image) — so the URL unfurls correctly in Outlook/Teams before any JavaScript runs. Verified live on the Vercel preview.

Rule note: no em-dash appears anywhere in the page's on-page prose (Round 3 purge, held through Round 4; en-dashes in numeral ranges like 1.9–5%, 3–5%, and ZT2000–ZT7000 remain). Em-dashes in this document are documentation formatting only.
