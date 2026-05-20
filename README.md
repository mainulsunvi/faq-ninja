# FAQ Ninja: AI Forge — Complete Feature Matrix

> **App Name:** FAQ Ninja: AI Forge  
> **Tagline:** Slash questions, not sales.  
> **Platform:** Shopify App Store  
> **Last Updated:** 2026-05-21

---

## Feature Scoring Legend

| Field | Description |
|-------|-------------|
| **Tier** | **Free** = available on free plan · **Pro** = paid plans only · **Free+Pro** = limited on free, full on paid |
| **Priority** | **P0** = Must-have for MVP · **P1** = Important, launch soon after MVP · **P2** = Nice-to-have, future roadmap · **P3** = Differentiator, build when ready |
| **Uniqueness** | **1** = Table stakes, all competitors have it · **2** = Most competitors have it · **3** = Some competitors have it · **4** = Rare, few competitors · **5** = No competitor has this, unique idea |
| **Implementation** | Tech approach, library, API, or idea to build it |

---

## 1. Core FAQ Creation & Editing

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 1 | Unlimited FAQs & FAQ Groups | Free+Pro | P0 | 1 | Store FAQs as Shopify metaobjects or app-owned DB (PostgreSQL/MySQL). No hard limit on records. |
| 2 | Rich Text Editor (bold, italic, links, lists) | Free | P0 | 1 | Use TipTap or Quill.js as the WYSIWYG editor in the admin panel. Save as HTML. |
| 3 | HTML Editor (direct code editing) | Pro | P1 | 1 | Add a code-view toggle in TipTap editor. Use CodeMirror for syntax highlighting. |
| 4 | Markdown Support | Free | P1 | 2 | Parse markdown via `marked.js` on save, render as HTML on storefront. Toggle between edit modes. |
| 5 | Drag-and-Drop Builder (reorder FAQs/groups) | Free | P0 | 2 | Use `dnd-kit` (React) or SortableJS for drag-and-drop reordering. Store `position` field in DB. |
| 6 | AI-Generated FAQ Content | Free+Pro | P0 | 2 | Use OpenAI API / Shopify Magic API. Prompt: "Generate 5 FAQs for [product name]: [description]". Limit free tier to 10 AI generations/month. |
| 7 | Import/Export FAQs (CSV/JSON) | Free | P1 | 2 | CSV: use Papa Parse for import/export. JSON: native JS. Map columns to FAQ fields. Download as file. |
| 8 | Custom URL for FAQ Page | Free | P0 | 2 | Use Shopify App Bridge + Shopify Admin API to register custom URL paths like `/pages/faq-ninja`. |
| 9 | Undo/Redo Edits | Free | P1 | 3 | Implement command pattern with history stack in React state. Limit to 50 steps. |
| 10 | FAQ Categories/Groups | Free | P0 | 1 | Simple taxonomy: Category → Group → FAQ. DB tables with foreign keys. Admin UI with tree view. |

---

## 2. Display & Layout Options

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 11 | Accordion Layout | Free | P0 | 1 | Build with HTML `<details>/<summary>` + CSS animation. Or custom React component with `max-height` transition. |
| 12 | Tab Layout | Free | P1 | 2 | Use Shopify Polaris Tabs component in admin. On storefront: custom CSS tabs with JS toggle. |
| 13 | Pre-designed FAQ Templates (12+ themes) | Free+Pro | P0 | 2 | Build 3 free + 9 pro Liquid/JSON templates. Use Shopify Theme App Extensions to inject. Let merchant preview before applying. |
| 14 | Sidebar FAQ Widget | Pro | P1 | 3 | App Block that renders as a sticky sidebar. Use Shopify Theme App Extension + `app-block` with position: fixed/sidebar layout. |
| 15 | FAQ Page Search Bar | Free+Pro | P0 | 2 | Free: basic keyword search (JS `.filter()` on FAQ titles). Pro: fuzzy search using Fuse.js or MiniSearch library. |
| 16 | Search Filters & Keywords | Pro | P2 | 3 | Tag FAQs with keywords. Use Fuse.js with custom weights. Add filter UI (category, tag, keyword). |
| 17 | Half-Width Sections | Pro | P2 | 3 | CSS Grid layout option. Two-column FAQ display. Configurable in template settings. |
| 18 | Product Page FAQs | Free | P0 | 1 | Use Shopify App Block to inject FAQ section on product pages. Link FAQs to product IDs via DB. |
| 19 | Collection Page FAQs | Pro | P1 | 2 | App Block on collection pages. FAQs tied to collection IDs. Useful for category-wide questions (e.g., "All shoes sizing"). |
| 20 | Cart Page & Cart Drawer FAQs | Pro | P2 | 4 | Use Shopify App Bridge + Theme App Extension targeting cart page. Show shipping/return FAQs. Few apps do this. |
| 21 | Embed FAQ on Any Page | Free | P1 | 2 | Provide embed snippet `<div id="faq-ninja-widget"></div>` + JS. Or use Shopify App Blocks for any page. |
| 22 | Mouse-Over / Hover FAQ Preview | Pro | P2 | 3 | CSS tooltip on hover showing FAQ answer preview. Use `::after` pseudo-element + `data-tooltip` attribute. |
| 23 | Product Description Tabs & Accordions | Pro | P1 | 2 | Parse product description into tabs (by H2 headers or `<hr>`). Use Simesy-style auto-splitting. App Block injection. |

---

## 3. Customization & Branding

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 24 | Custom Fonts & Colors | Free | P0 | 1 | Color picker via Shopify Polaris `TextField type="color"`. Font selector from Google Fonts API. Save as CSS custom properties. |
| 25 | Custom CSS Editor | Pro | P1 | 1 | CodeMirror editor in admin. Inject custom `<style>` tag via App Block. Validate CSS before saving. |
| 26 | Mobile Responsive Design | Free | P0 | 1 | CSS media queries + flexbox/grid. Test with Chrome DevTools device mode. Use `clamp()` for fluid typography. |
| 27 | Remove "Powered by FAQ Ninja" Branding | Pro | P2 | 1 | Simple toggle. Free plan shows small branding link. Pro plan hides it. Check on render. |
| 28 | Global Styles (apply across all pages) | Free | P1 | 2 | One central style config that applies to all FAQ widgets. Save in app DB, inject via Liquid. |
| 29 | Custom Code Injection (head/body) | Pro | P2 | 3 | Allow merchants to add custom JS/CSS snippets. Inject via `{{ content_for_header }}` hook. |
| 30 | Custom FAQ Icon Library (50+ icons) | Free+Pro | P1 | 4 | Bundle a custom SVG icon set. Free: 10 basic icons. Pro: 50+ icons including ninja-themed ones. Use React component `<FAQIcon name="ninja-star" />`. |

---

## 4. AI & Smart Features

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 31 | AI FAQ Content Generation | Free+Pro | P0 | 2 | OpenAI API with structured prompt. Free: 10 generations/mo. Pro: unlimited. Use GPT-4o-mini for cost efficiency. |
| 32 | AI-Powered Instant Answers (auto-reply to customer questions) | Pro | P1 | 3 | Build a chat widget. When customer types a question, use RAG: embed existing FAQs, find top-K matches via cosine similarity, generate answer with LLM. |
| 33 | Live Chat Integration | Pro | P2 | 2 | Build lightweight chat widget or integrate with Shopify Inbox / Tidio. Use WebSocket (Socket.io) for real-time. |
| 34 | AI-Powered FAQ Suggestions | Free+Pro | P1 | 3 | Analyze product title + description + tags → suggest FAQ questions merchant hasn't added. Use GPT API. Show as "Recommended FAQs" in admin. |
| 35 | Keyword & Semantic Search | Pro | P1 | 4 | Embed all FAQs with OpenAI embeddings API. Store vectors in Pinecone or pgvector. Query with cosine similarity. Free: keyword only. Pro: semantic. |
| 36 | Auto-Generate FAQs from Product Data | Pro | P0 | 5 | **Unique!** Parse product title, description, specs, variants, metafields → auto-generate 5-10 relevant FAQs. One-click bulk generate for all products. No competitor does this well. |
| 37 | AI Chatbot for FAQ (standalone widget) | Pro | P3 | 4 | Full conversational AI widget. Use RAG over store's FAQ knowledge base. Powered by GPT-4o-mini. Floating chat bubble on storefront. |

---

## 5. SEO & Visibility

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 38 | Google FAQ Schema (JSON-LD) | Free | P0 | 1 | Auto-generate JSON-LD `<script type="application/ld+json">` for FAQ pages. Use schema.org/FAQPage. Validate with Google Rich Results Test. |
| 39 | Rich Snippets for Search Results | Free | P0 | 2 | Same JSON-LD output. Ensure FAQ schema renders on the dedicated FAQ page + product pages. Test with Google Search Console. |
| 40 | SEO-Optimized FAQ Pages (meta title, description, URL) | Free | P1 | 2 | Allow merchants to set custom meta title, description, URL handle for FAQ page. Use Shopify SEO fields. |
| 41 | Internal Linking (link FAQs to products/pages) | Pro | P2 | 3 | In FAQ editor, allow inserting internal links to products/collections. Use Shopify Admin API to search products and insert `<a>` tags. |
| 42 | URL Optimization (slug customization) | Free | P1 | 2 | Let merchant customize the FAQ page URL slug. E.g., `/pages/help-center` instead of `/pages/faq-ninja`. Use Shopify redirect API. |

---

## 6. Multilingual & Localization

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 43 | Multi-Language Support | Free+Pro | P1 | 2 | Store FAQ translations in DB keyed by locale. Use Shopify Liquid `locale` variable to render correct language. Free: 1 language. Pro: unlimited. |
| 44 | Auto-Translation (AI-powered) | Pro | P2 | 3 | Use DeepL API or GPT-4 for auto-translation. One-click "Translate all FAQs" button. Human review mode before publishing. |
| 45 | Multiple Main FAQ Pages (per language) | Pro | P2 | 3 | Create separate FAQ pages per locale. E.g., `/en/faq`, `/fr/faq`, `/es/faq`. Use Shopify Markets + locale routing. |
| 46 | RTL Language Support (Arabic, Hebrew, Urdu) | Free | P2 | 5 | **Unique!** Add `dir="rtl"` CSS support. Mirror layout for RTL. No competitor offers this. Captures huge Middle East market. |

---

## 7. Analytics & Insights

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 47 | FAQ Page View Analytics | Free+Pro | P1 | 2 | Track page views via Shopify Web Pixel API or custom JS tracker. Show in admin dashboard with charts (Recharts library). |
| 48 | Search Analytics (what customers search for) | Pro | P1 | 4 | Log all search queries. Show top searches, zero-result searches (opportunity to add new FAQs!). Store in DB with timestamp. |
| 49 | Customer Feedback on FAQs (helpful / not helpful) | Free | P1 | 3 | Thumbs up/down button on each FAQ. Track votes in DB. Show "X% found this helpful" on storefront. |
| 50 | FAQ Click Heatmap (which questions get clicked most) | Pro | P2 | 5 | **Unique!** Track click events per FAQ. Render as a visual heatmap in admin (color-coded: red=hot, blue=cold). Use canvas/Chart.js. |
| 51 | Conversion Tracking (FAQ → Purchase) | Pro | P2 | 5 | **Unique!** Track if a customer who viewed/clicked a FAQ later purchased. Use Shopify Analytics API + session tracking. Proves ROI to merchant. |
| 52 | FAQ View-to-Click Rate | Pro | P2 | 4 | Calculate ratio: views / clicks per FAQ. Shows which FAQs are seen but ignored. Helps merchants improve content. |

---

## 8. Media & Rich Content

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 53 | Images in FAQs | Free | P0 | 1 | Upload images via Shopify Admin file picker or drag-drop. Use Shopify CDN for hosting. Render `<img>` in FAQ answer. |
| 54 | Videos in FAQs | Pro | P1 | 2 | Support YouTube/Vimeo embeds via URL. Or upload MP4 to Shopify CDN. Render as `<iframe>` or `<video>` tag. |
| 55 | Links in FAQs (internal & external) | Free | P0 | 1 | Rich text editor link button. Validate URLs. Open external links in new tab (`target="_blank"`). |
| 56 | Tags for FAQs (for filtering & organization) | Free | P1 | 2 | Tag system like blog posts. Multi-select tag input in admin. Filter by tag on storefront. |
| 57 | File Attachments (PDF, size charts, manuals) | Pro | P1 | 5 | **Unique!** Upload PDF/DOC files attached to FAQs. Use Shopify CDN or app storage. Show download link with file icon. Great for B2B, electronics, apparel. |

---

## 9. Integration & Compatibility

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 58 | Shop App Integration | Pro | P2 | 2 | Ensure FAQ content renders in Shop app via Shopify Storefront API. Test with Shop app preview. |
| 59 | Online Store 2.0 (App Blocks / App Embed) | Free | P0 | 1 | Build using Shopify Theme App Extensions. Use `app-block` for section injection and `app-embed` for global widgets. |
| 60 | Google Tag Manager Integration | Pro | P2 | 3 | Allow merchant to add GTM container ID. Fire events: `faq_view`, `faq_click`, `faq_search`. Track in GA4. |
| 61 | Shopify Admin Native Feel (Polaris UI) | Free | P0 | 1 | Build admin UI with Shopify Polaris components. Use App Bridge for navigation. Follow Shopify design guidelines. |
| 62 | Works with Any Shopify Theme | Free | P0 | 1 | Use App Blocks (not theme edits). Test with top 10 themes: Dawn, Sense, Craft, Taste, Studio, etc. |
| 63 | Shopify Flow Integration (triggers & actions) | Pro | P2 | 4 | **Unique opportunity!** Create Flow triggers: "FAQ created", "FAQ search has no results". Actions: "Send email", "Update FAQ". |
| 64 | Webhook Notifications | Pro | P2 | 3 | Send webhooks on events: new FAQ, FAQ updated, new search query with no results. Let merchants connect to Zapier/Make. |

---

## 10. Unique / Differentiating Features (Competitive Moat)

| # | Feature | Tier | Priority | Uniqueness | Implementation Idea |
|---|---------|------|----------|------------|---------------------|
| 65 | Bulk AI Generate (FAQs for ALL products at once) | Pro | P0 | 5 | **Unique!** Queue all products → batch API call to GPT → generate 5 FAQs per product → save to DB. Show progress bar. No competitor offers bulk AI. |
| 66 | FAQ A/B Testing (test different FAQ wording) | Pro | P3 | 5 | **Unique!** Create 2 variants of an FAQ. Randomly show Variant A or B to visitors. Track which reduces support tickets / increases conversion. Use session-based splitting. |
| 67 | Smart FAQ Recommendations (based on support tickets) | Pro | P2 | 5 | **Unique!** If integrated with helpdesk (Gorgias, Zendesk), analyze support ticket topics → suggest FAQs to add. "You got 23 tickets about 'return policy' — add an FAQ!" |
| 68 | Google Search Result Preview (FAQ snippet preview) | Free | P1 | 5 | **Unique!** Show merchant a preview of how their FAQ will appear in Google search results (rich snippet). Visual validation before publishing. Build with HTML/CSS mockup of Google SERP. |
| 69 | FAQ Import from Competitor Stores | Pro | P3 | 5 | **Unique!** Enter a competitor URL → scrape their FAQ page → AI rewrites in merchant's tone → import. Use web scraper + GPT rewriting. Handle copyright ethically. |
| 70 | Dynamic FAQ Display (based on customer behavior) | Pro | P3 | 5 | **Unique!** Show different FAQs based on customer segment, location, or browsing history. E.g., international shoppers see shipping FAQs first. Use Shopify Customer Segments API. |
| 71 | FAQ Version History | Pro | P2 | 4 | **Unique!** Keep history of all FAQ edits. Restore previous versions. Like Git for FAQs. Store revisions with timestamp and diff. |
| 72 | Voice Search for FAQs | Pro | P3 | 5 | **Unique!** Add voice input to FAQ search bar using Web Speech API. Hands-free FAQ browsing. Accessibility win. |

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| Total Features | 72 |
| Free Tier Features | 28 |
| Pro (Paid) Features | 26 |
| Free+Pro (Limited Free) | 18 |
| P0 (MVP Must-Have) | 18 |
| P1 (Post-MVP Important) | 24 |
| P2 (Future Roadmap) | 20 |
| P3 (Differentiator) | 10 |
| Uniqueness 5 (No competitor) | 14 |
| Uniqueness 4 (Rare) | 9 |
| Uniqueness 3 (Some have it) | 14 |
| Uniqueness 2 (Most have it) | 20 |
| Uniqueness 1 (Table stakes) | 15 |

---

## MVP (Phase 1) — Launch Features (P0 Only)

| # | Feature | Tier | Uniqueness |
|---|---------|------|------------|
| 1 | Unlimited FAQs & FAQ Groups | Free+Pro | 1 |
| 2 | Rich Text Editor | Free | 1 |
| 5 | Drag-and-Drop Builder | Free | 2 |
| 6 | AI-Generated FAQ Content | Free+Pro | 2 |
| 8 | Custom URL for FAQ Page | Free | 2 |
| 10 | FAQ Categories/Groups | Free | 1 |
| 11 | Accordion Layout | Free | 1 |
| 13 | Pre-designed FAQ Templates (3 free + 9 pro) | Free+Pro | 2 |
| 15 | FAQ Page Search Bar | Free+Pro | 2 |
| 18 | Product Page FAQs | Free | 1 |
| 24 | Custom Fonts & Colors | Free | 1 |
| 26 | Mobile Responsive Design | Free | 1 |
| 28 | Global Styles | Free | 2 |
| 30 | Custom FAQ Icon Library | Free+Pro | 4 |
| 31 | AI FAQ Content Generation | Free+Pro | 2 |
| 36 | Auto-Generate FAQs from Product Data | Pro | 5 |
| 38 | Google FAQ Schema (JSON-LD) | Free | 1 |
| 39 | Rich Snippets for Search Results | Free | 2 |
| 59 | Online Store 2.0 (App Blocks) | Free | 1 |
| 61 | Shopify Admin Native Feel (Polaris) | Free | 1 |
| 62 | Works with Any Shopify Theme | Free | 1 |
| 65 | Bulk AI Generate (ALL products) | Pro | 5 |

---

*Generated for FAQ Ninja: AI Forge — Shopify App Development Planning*
