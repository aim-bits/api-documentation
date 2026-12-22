Design a complete API documentation experience for LDB Africa (www.ldbafrica.com) — desktop-first at 1440px, with a clear mobile adaptation. This is a developer-facing product documentation site, not a marketing page. Tone must be calm, precise, high-trust, and minimal.

BRAND SYSTEM (strict)
- Background: solid #05000C (no mesh, no glow orbs, no grid, no decorative gradients)
- Surface / cards / code blocks: #0D0714
- Borders: 1px solid rgba(255,255,255,0.12)
- Brand purple: #B401BD (accents, active states, left-nav indicator, note callouts only)
- Brand bright: #D400E0 (rare hover only)
- Text primary: #FFFFFF
- Text muted: rgba(255,255,255,0.75)
- Text dim: rgba(255,255,255,0.55)
- Success: #10B981 | Warning: #F59E0B | Error: #EF4444
- Typography: Outfit for headings, Inter for body, DM Mono for code, paths, IDs, amounts, table headers, and section labels

DESKTOP LAYOUT (1440px)
- Sticky top bar (full width):
  - Left: LDB Africa wordmark
  - Centre/right nav links: Docs · API Reference · Status
  - Far right: “Dashboard” outline button
- Below top bar, three-zone layout:
  1. Left sticky sidebar (~260px)
  2. Main content column (max-width ~740px, generous left/right padding)
  3. Optional right rail (~200px) “On this page” with anchor links (visible only ≥1280px)

LEFT SIDEBAR
- Search input at top: placeholder “Search docs…”
- Grouped navigation with small uppercase section labels (DM Mono 11px, dim)
- Navigation order exactly:
  1. Introduction
  2. Key concepts
  3. Environments
  4. Quickstart
  5. API keys
  6. Authentication & signing
  7. Request conventions
  8. Hosted checkout
  9. Endpoints (nested: Checkouts, Transactions, Refunds, Customers, Subscription plans, Subscribers, Subscription invoices)
  10. Webhooks
  11. Status reference
  12. HTTP errors
  13. Sandbox & go-live
  14. Security checklist
  15. Support & versioning
  16. Appendices
- Active item: 2px solid #B401BD left border + brighter white text
- Nested endpoint items indented

MAIN CONTENT PATTERNS TO DESIGN (show all of these on the page)
1. Breadcrumb + page title (Outfit bold ~28px) + short muted intro paragraph
2. Endpoint card:
   - Method badge (POST = green, GET = blue, PATCH = amber, DELETE = red)
   - Path in DM Mono
   - One-line description
   - Language tabs: Python | Node.js | Go | PHP | cURL
   - Dark code block (#0D0714) with copy button top-right
   - Optional “Try” button (secondary)
3. Clean data table (example: required headers or status list) with subtle horizontal rules only, DM Mono for technical values
4. Callout boxes:
   - Note (purple accent) — for product rules such as rate lock
   - Warning (amber) — for underpayment / wrong network
   - Danger (red) — for auth/security warnings
5. Status pills: paid (green), underpaid (purple tint), under_review (amber), expired (dim), failed (red)
6. Right rail “On this page” with smooth-scroll anchor links matching the current section headings

MOBILE ADAPTATION (390px frame also required)
- Top bar collapses to wordmark + hamburger
- Hamburger opens full-height left-nav drawer
- Code blocks scroll horizontally
- Tables become stacked cards or horizontal scroll
- “On this page” becomes a compact accordion under the title
- Same colours, type, and component styles; only layout changes

CONTENT HIERARCHY & SPACING
- Clear visual hierarchy, generous whitespace, one primary focus per section
- No marketing language, no decorative illustrations, no glassmorphism
- Code and tables must feel precise and trustworthy

DELIVERABLES IN THE DESIGN
- Desktop 1440px full page showing Introduction + Quickstart + one full endpoint example (POST /v1/checkouts) + table + note callout + status pills
- Mobile 390px version of the same page
- Component close-ups: endpoint card, code block with tabs, callout variants, status pills, sidebar active state

OVERALL FEEL
A serious payments-infrastructure documentation site that a backend engineer trusts immediately. Every element exists to help someone integrate faster and make fewer mistakes. Nothing decorative competes with the content.