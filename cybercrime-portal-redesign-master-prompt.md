# Suraksha — Cyber Safety Portal (Redesign Concept)
### Master build prompt for OpenAI Codex

You are building a modern, front-end-only redesign concept of India's National Cyber Crime Reporting Portal (cybercrime.gov.in), reimagined as a calmer, more human, more visually confident experience — while keeping every function the original site offers. The centerpiece is **Mitra**, a conversational AI assistant that lets a person describe what happened in their own words and turns it into a structured "Problem Request" (complaint ticket). There is no backend and no database — everything persists in the browser via `localStorage`. Build the whole thing as one Vite + React + TypeScript project.

Read the full spec below before writing code. Section 0 is non-negotiable; everything after it is the actual design and build brief.

---

## 0. Read first — non-negotiable ground rules

1. **This is a concept redesign, not the real government site.** It's inspired by the public structure of cybercrime.gov.in but is not affiliated with the Government of India, Ministry of Home Affairs, or I4C. **Do not** use the State Emblem of India, the Ashoka Chakra, "Government of India" wordmarks, or any official seal — design an original mark for this project instead (see §2).
2. **Label it as a concept everywhere it matters.** A small "Concept Redesign" badge in the header, and a footer line pointing anyone with a real complaint to the actual portal (cybercrime.gov.in) and the real helpline (**1930**).
3. **No backend, no database.** Every Problem Request, suspect report, volunteer sign-up, and feedback entry is written to and read from `localStorage` only. Say so in plain language at the point of data entry — this is a portfolio demo, not a substitute for filing with police.
4. **Never fake a case-progress status.** Nothing here is actually transmitted to anyone, so don't show "Under Investigation" or "Assigned to Officer" — the honest state is "Saved on this device." Show that instead.
5. **Don't invent real officials.** For the nodal-officer directory, use clearly-labeled placeholder data or link out to the real official list — never attribute a fabricated name/number to a real post.

These five rules protect a real visitor from being misled and protect you from shipping something that looks like it's impersonating a government service. Everything else below is normal product spec.

---

## 1. What you're building

A single-page-application called **Suraksha** ("protection/trust" — feel free to rename) that mirrors the full functional scope of cybercrime.gov.in — three-category crime reporting, complaint tracking, suspect/scam checking, cyber-safety education, a volunteer program, and a nodal-officer directory — but rebuilt with modern IA, real typography, restrained motion, and one new capability the original doesn't have: **Mitra**, a chat-style assistant that interviews the user conversationally and files the report for them instead of making them fight a long form.

The audience is everyday Indian citizens, many reporting a crime for the first time, some scared or embarrassed, some elderly or not very tech-fluent. Design for that person, not for a designer reviewing a portfolio.

---

## 2. Design direction

**Emotional thesis:** someone arriving here is often disoriented or afraid. The site's whole job is to feel like a steady hand — the calm, competent presence of someone who has seen this before and knows exactly what to do next. Not corporate-cold, not falsely cheerful.

**Signature element — "The Beacon."** A single abstract motif: a radiating point of light, like a lighthouse beam or a compass rose, rendered as gold arcs on deep navy. Use it three times, each meaningfully: (1) as a quiet animated backdrop behind the homepage hero, (2) as Mitra's "thinking" indicator instead of a generic three-dot typing animation, (3) as the confirmation state when a Problem Request is created — the beacon settles from pulsing into a steady glow, meaning *you're on record, help is oriented toward you now*. This single idea is what someone should remember about the site.

**"Modern, classic" means:** the visual confidence of a well-run public-trust institution — generous whitespace, one characterful serif used sparingly for editorial weight, a disciplined color system, restrained motion — not a playful mascot-driven app and not a cold brutalist dashboard. Avoid, specifically:
- Warm cream backgrounds paired with a high-contrast serif and a terracotta/clay accent — this exact combination has become an AI-generated-design cliché.
- Near-black backgrounds with a single neon/acid accent.
- Newspaper-style hairline rules with zero border-radius everywhere.
- A generic sparkle icon to mean "AI" — use the Beacon or a Lucide `Compass`/`Radar` icon for Mitra instead.
- Emoji or clip-art "stickers" anywhere in the UI. Icons are Lucide (`lucide-react`) only, one consistent stroke weight (1.5–2px), sized on a 16/20/24/32px scale, colored via `currentColor` so they inherit the token system.

Commit to the navy as the *dominant* color and gold as a *sharp, sparing* accent — one strong color story, not several timid ones evenly spread around.

---

## 3. Design system

### 3.1 Color tokens

| Token | Hex | Role |
|---|---|---|
| `--color-harbor-900` | `#0F2A47` | Primary/dominant — header, footer, hero, nav. Authority and calm. |
| `--color-harbor-950` | `#081826` | Deep navy — dark-mode background, heavy shadows |
| `--color-paper` | `#F7F8FA` | Page background, light mode — cool off-white, *not* cream |
| `--color-surface` | `#FFFFFF` | Cards, form panels, modals |
| `--color-beacon` | `#E9A23B` | Sharp accent — CTAs, active states, the Beacon motif. Use sparingly. |
| `--color-clear` | `#1F9E6D` | Success, resolved states, "hope fulfilled" |
| `--color-caution` | `#C64B4B` | Real validation errors only — never decorative |
| `--color-ink` | `#14212F` | Body text, light mode |
| `--color-mist` | `#64758A` | Secondary text, captions, placeholders |

```css
:root {
  --color-harbor-900: #0F2A47;
  --color-harbor-950: #081826;
  --color-paper: #F7F8FA;
  --color-surface: #FFFFFF;
  --color-beacon: #E9A23B;
  --color-clear: #1F9E6D;
  --color-caution: #C64B4B;
  --color-ink: #14212F;
  --color-mist: #64758A;
}
[data-theme="dark"] {
  --color-paper: #0A1420;
  --color-surface: #131F30;
  --color-ink: #E8EDF3;
  --color-mist: #93A3B8;
}
```

Ship both themes; default to light (higher trust/legibility for a broad public-safety audience), with a header toggle.

### 3.2 Typography

| Role | Typeface | Usage |
|---|---|---|
| Display | **Fraunces** (serif, variable) | Hero headline + major section titles only. Never body copy, never UI chrome. |
| Body / UI | **General Sans** | Paragraphs, nav, buttons, labels, form fields — everything functional |
| Reference / data | **IBM Plex Mono** | Ticket IDs, timestamps, reference codes — gives them an "official record" feel |

Avoid Inter, Roboto, Arial, and Space Grotesk — all are overused defaults that read as generic.

### 3.3 Motion

One orchestrated hero entrance (staggered reveal) beats scattered micro-animations everywhere. Use it for: hero load, the Mitra panel opening, and the ticket-confirmation beacon settling. Everything else (hover states, accordions) should be quick (150–200ms) and quiet. Respect `prefers-reduced-motion` globally.

---

## 4. Tech stack & data model

**Stack:** React 18 + Vite + TypeScript · Tailwind CSS · `lucide-react` · Framer Motion (`motion`) · React Router · no state library required — a small `useLocalStorageState` hook is enough.

**Suggested structure:**
```
src/
  assets/            (Beacon SVG motif, favicon, og-image)
  components/
    layout/          Header, MegaPanel, Footer, LanguageToggle, AccessibilityToggle
    home/            Hero, CategoryCards, ScamAlertBanner, AdvisoryTicker, LearningGrid
    report/          ReportWizard, CategorySelect, steps/*, TicketConfirmation
    mitra/           MitraLauncher, MitraPanel, MessageBubble, mitraFlow.ts
    track/           TrackForm, TicketDetailCard
    learning/        FaqAccordion, SafetyTipCard, AdvisoryList
    suspect/         CheckSuspectForm, ReportSuspectForm
    volunteers/      VolunteerInfo, VolunteerInterestForm
    shared/          Button, Input, Modal, Badge, StatusPill, EmptyState
  data/              staticContent.ts, nodalOfficers.json, sampleAdvisories.json
  hooks/             useLocalStorageState.ts, useTickets.ts
  lib/               ticketId.ts, i18n.ts
  pages/             Home, Report, Track, Learn, ScamCheck, Volunteers, Contact, Privacy, Disclaimer
  styles/            tokens.css, globals.css
```

**Core data model** (this is what both the manual report wizard and Mitra ultimately produce):

```ts
interface ComplaintTicket {
  id: string;                    // e.g. "SRK-2026-8F3K2Q"
  category: "women_child" | "financial_fraud" | "other_cybercrime";
  subCategory?: string;
  isAnonymous: boolean;
  description: string;
  incidentDate: string;          // ISO date
  evidenceNotes?: string[];      // user-described evidence (text), no file uploads for v1
  contact?: { name?: string; phone?: string; email?: string };
  urgent: boolean;               // true for active financial fraud / ongoing threat
  status: "logged_locally";      // see Ground Rule #4 — don't fabricate progress states
  createdAt: string;             // ISO timestamp
}
```

```ts
function generateTicketId(): string {
  const year = new Date().getFullYear();
  const suffix = Date.now().toString(36).toUpperCase().slice(-6);
  return `SRK-${year}-${suffix}`;
}
```

Store the array under `localStorage["suraksha_tickets"]`. Separate keys for `suraksha_suspect_reports`, `suraksha_volunteer_signups`, `suraksha_feedback`.

---

## 5. Complete site map — nothing from the original gets dropped

I checked the live megamenu on cybercrime.gov.in to make sure this is complete, then regrouped it by what a visitor is trying to *do* rather than by government department:

| Original section | Redesigned equivalent |
|---|---|
| Home | Home — hero, 3 category cards, Scam Alert banner, Latest Advisories strip, Learning grid |
| Register a Complaint → Women/Children (Anonymous / Register & Track) | Report → **Women & Child Safety**, with an anonymous toggle as the very first step |
| Register a Complaint → Financial Fraud | Report → **Financial Fraud** — urgent-flow styling, persistent "Call 1930" CTA |
| Register a Complaint → Other Cyber Crime | Report → **Other Cyber Crime** |
| Track your Complaint | **Track Your Request** — look up a Problem Request by reference ID |
| Suspect Repository (check mobile/email/URL/site) | **Scam Check** — demo lookup against a small bundled sample list, clearly labeled illustrative |
| Report Suspect to I4C / Report Abuse to Social Media | **Scam Check → Report a Suspect** (saved locally) |
| TAFCOP (know your mobile connections) | External-resource card linking to the real TAFCOP tool — this needs real telecom backend access, don't rebuild it |
| File an Appeal with GAC | External-resource card linking to the real GAC portal, same reasoning |
| Cyber Volunteers (concept / T&C / register) | **Volunteers** page — concept explainer + "express interest" form (local) |
| Learning Corner → FAQ | FAQ accordion |
| Learning Corner → Advisories / Daily Digest | Latest Advisories list |
| Learning Corner → Cyber Safety Tips + Cyber Awareness | Combined **Learn** hub — card grid by scam type (UPI fraud, OTP fraud, digital-arrest scams, sextortion, fake job offers, KYC-update fraud, romance/investment scams) |
| Learning Corner → Media Gallery | Optional simplified resource/video strip on the Learn page |
| Learning Corner → Training Resources | Linked from the Learn page footer |
| Screen Reader link | Rolled into the Accessibility Statement + header toggle |
| RTI / CPGRAMS public notices | Small "Notices" list, footer-linked |
| Contact Us / Nodal Officer list | **Contact** page — static state-wise directory (placeholder data per Ground Rule #5) |
| Feedback | Feedback form (saved locally) |
| Website Policies / Privacy Policy / Disclaimer | Footer legal pages, rewritten to honestly describe localStorage-only data handling |
| Social channels (Cyber Dost) | Footer social row, linking to the real official channels for genuine safety content |
| 1930 helpline banner | Persistent helpline strip, sticky on mobile |
| Hindi/English language toggle | Header language toggle — ship English + Telugu at launch, i18n-ready for more |
| High-contrast toggle | Header accessibility toggle (contrast + font size) |
| National Emblem / government branding | Replaced by an original mark — see Ground Rule #1 |

---

## 6. Page & component specs

**Home** — Hero with the Beacon motif and headline (see §8 for sample copy) → three category cards (icons: `HeartHandshake`, `IndianRupee`, `ShieldAlert`) → dismissible Scam Alert banner (rotate 1–2 generic current-scam warnings) → horizontally-scrolling Latest Advisories strip (`Megaphone` icon) → Learning Corner grid (4 cards: Citizen Guide, Safety Tips, Awareness, Advisories) → footer.

**Report** (`/report/:category`) — A step wizard, not one long form: (1) category + anonymous toggle if applicable, (2) what happened (guided prompts, not a blank textarea), (3) when + evidence notes, (4) contact info (skippable if anonymous), (5) review & confirm. On submit: generate the ticket, animate the Beacon into its steady "settled" state, show the reference ID in `IBM Plex Mono`, offer "Copy reference ID" and "Print / Save as PDF" (use the browser's native print dialog — no PDF library needed).

**Mitra** — floating launcher bottom-right (`Compass` icon on a Beacon-colored circle, not a sparkle). Full spec in §7.

**Track** — single input for a reference ID, pulls from `localStorage`, shows a `TicketDetailCard` with "Saved on this device on [date]" (see Ground Rule #4) rather than a fake status pipeline.

**Scam Check** — two tabs: "Check a Suspect" (search a bundled JSON of example red-flag identifiers, clearly labeled as a demo dataset, not a live I4C lookup) and "Report a Suspect" (simple form → local storage). Include the two external-resource cards for TAFCOP and GAC.

**Learn** — FAQ accordion, Safety Tips card grid, Advisories list. Write real, useful, non-generic safety content per scam type — this is genuinely one of the most useful parts of the original site, don't let it be an afterthought.

**Volunteers** — concept explainer + short interest form saved locally.

**Contact** — static nodal-directory table + the persistent 1930 strip + a feedback form.

**Footer legal pages** — Privacy, Disclaimer, Website Policies, Accessibility Statement, Sitemap. Privacy Policy in particular should plainly explain: "This demo stores your entries only in your browser's local storage. Nothing is sent to a server. Clearing your browser data deletes it permanently."

---

## 7. Mitra — the AI assistant

**Persona:** warm, brief, non-judgmental, never alarmed. Never asks for OTPs, passwords, or full card numbers (state this explicitly in Mitra's first message — it doubles as user education). Talks like a competent friend, not a corporate bot.

**Urgency handling:** if the person's category is Financial Fraud, or their message implies money is moving right now or a child is in immediate danger, Mitra's *very next reply* leads with a prominent inline banner: "If this is happening right now, call **1930** (cyber fraud) or **112** (emergency) — I'll help with the rest after." Then it continues the conversation. This isn't a footer disclaimer, it has to interrupt the flow at the moment it matters.

### Plan A — default, no external API (build this first)
A deterministic, branching conversation, styled exactly like a chat (bubbles, quick-reply chips, a typing indicator that uses the Beacon animation instead of three dots):
1. Greet, ask category via 3 quick-reply chips.
2. 2–4 branch-specific follow-up questions (mix of quick-reply chips and short free text).
3. Financial Fraud branch always asks the urgency question first.
4. Mitra reflects the details back in plain language for confirmation ("Here's what I've got — a phishing SMS asking for a bank OTP, on 20 August. Sound right?").
5. On confirmation, generate the `ComplaintTicket`, show the reference ID, offer the same copy/print actions as the manual wizard.

This needs zero API keys, works fully offline, and is the right default for a project with no backend.

### Plan B — optional upgrade, real LLM
If you want genuinely open-ended understanding instead of branching questions, wire Mitra to an LLM through a **serverless function** (e.g. a Vercel API route), never by calling the provider directly from the browser — an API key inlined in client code is visible to anyone who opens dev tools. The serverless function holds the key; the browser only talks to your own `/api/mitra` route.

Suggested system prompt for that route:
```
You are Mitra, a calm, supportive assistant inside a cybercrime-reporting
demo site (not a real police system).

- Ask one short, plain-language question at a time.
- Never ask for OTPs, passwords, or full card numbers.
- If the message suggests money is moving right now, or a child is in
  immediate danger, your first line must be: "Please call 1930 (cyber
  fraud) or 112 (emergency) right now — I'll help with the rest after."
  Then continue normally.
- Once you have a category, a short description, and a rough date, reply
  with a JSON object matching the ComplaintTicket schema and nothing else.
- Never claim this report has been sent to police — it is saved only on
  this visitor's device.
- Tone: warm, brief, non-judgmental. No corporate phrases, no exclamation
  overload.
```
Even with Plan B, the resulting ticket still only ever goes to `localStorage`.

---

## 8. Sample copy

**Hero headline:** "You're not alone in this."
**Hero subhead:** "Report a cybercrime, track every step, and talk to Mitra — any time, in your language."

**Category cards:**
- Women & Child Safety — "Report anonymously if you choose. You're in control of what you share."
- Financial Fraud — "Lost money to a scam? Every minute matters — start here."
- Other Cyber Crime — "Hacking, identity theft, harassment, and more."

**Empty state (Track page, no ticket found):** "No request found for that reference ID. Check the code from your confirmation screen, or start a new report."

**Error state (form validation):** "Enter a valid 10-digit mobile number — we'll only use it if you ask us to follow up."

Keep this register throughout: active voice, plain verbs, no filler, no false cheerfulness.

---

## 9. Build order

1. Scaffold project, install deps, wire up design tokens, build the layout shell (Header, MegaPanel, Footer, theme + language + accessibility toggles).
2. Home page end to end.
3. Report wizard (all 3 categories) → ticket generation → confirmation screen.
4. Mitra, Plan A, reusing the same ticket-generation logic as the wizard.
5. Track page.
6. Learn hub (FAQ, Safety Tips, Advisories) — write real content here, not lorem ipsum.
7. Scam Check (both tabs) + the two external-resource cards.
8. Volunteers + Contact + Feedback.
9. Footer legal pages, written honestly per §0.
10. Accessibility pass: contrast check, keyboard nav through the mega-panel, `aria-label`s on every icon-only button, `prefers-reduced-motion`.
11. Responsive pass, mobile-first, sticky 1930 strip on small screens.
12. Optional: Plan B for Mitra, if you set up a serverless function.

---

## 10. Acceptance checklist

- [ ] Every row in the §5 site-map table has a working equivalent
- [ ] No State Emblem, Ashoka Chakra, or Government of India branding anywhere
- [ ] "Concept Redesign" badge + real-portal/1930 footer note present on every page
- [ ] All writes/reads go through `localStorage` — no network calls except optional Plan B
- [ ] Track page shows "Saved on this device," never a fabricated progress status
- [ ] Mitra's urgency banner fires correctly for financial-fraud/urgent inputs
- [ ] Only Lucide icons used, no emoji, no stock stickers, consistent stroke width
- [ ] WCAG AA contrast, visible focus states, reduced-motion respected
- [ ] Responsive down to a 360px-wide screen
- [ ] Light and dark themes both implemented and toggleable

---

## 11. Final instruction

Build this end-to-end as a single Vite + React + TypeScript project, in the order given in §9. Make reasonable implementation choices anywhere this spec doesn't pin something down, staying consistent with the design system in §3 and the tone in §7–8, rather than stopping to ask. At the end, summarize any assumptions you made and anything from §5 you weren't able to fully implement.
