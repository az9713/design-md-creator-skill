# Design System Inspired by Notion

## 1. Visual Theme & Atmosphere

Notion's website is a masterclass in warm minimalism — a design philosophy that feels less like a tech product and more like a well-curated literary magazine. The canvas is a pure, quiet white (`#ffffff`) with near-black text rendered in `#37352f`, a warm dark brown-black that avoids the harshness of pure `#000000`. This single color decision — the warm near-black instead of neutral black — gives every surface a slightly parchment-like, tactile quality, as if the content exists on cream paper rather than a screen. The emotional register is focused, calm, and deeply human: the design says "this is where serious work happens."

The typographic system pairs a serif display font with a clean sans-serif for body and UI — a combination that signals editorial intelligence. Display headings lean on the weight and authority of serif forms to create a sense of permanence and craft. Body copy runs at relaxed line-heights that reward reading. The overall rhythm is leisurely but purposeful: plenty of whitespace, measured section breaks, no visual noise competing for attention. Letter-spacing is conservative — never dramatically tight or loose — keeping the text approachable and document-like rather than branded or performative.

What makes Notion unmistakably itself is the absence of a loud brand accent color. There is no Notion Blue, no Notion Green. The interactive color is essentially very dark — near-black CTA buttons on white — and the only chromatic accents come from the colored text and background options inside the product itself (red, orange, yellow, green, blue, purple, pink). The marketing surface stays resolutely neutral, letting the product's infinite customizability be the brand statement.

**Key Characteristics:**
- Warm near-black (`#37352f`) as primary text — parchment-feel over clinical digital black
- Pure white + warm cream (`#f7f6f3`) two-surface system — subtle warmth, never cold
- Serif display headings — editorial authority, document permanence
- Near-black CTA buttons — no loud accent color, confidence through restraint
- 4px–8px border radius — clean but not sharp, approachable
- Subtle diffuse shadows — depth through softness, not drama
- Content density philosophy — whitespace as breathing room, not emptiness

## 2. Color Palette & Roles

### Primary
- **Warm Black** (`#37352f`): Primary text color, heading color, icon fill. The brand's most distinctive choice — warm brown-black that reads as near-black but avoids digital harshness.
- **Pure White** (`#ffffff`): Page canvas, card surfaces, default block background.
- **CTA Black** (`#000000`): Primary button background, high-emphasis interactive elements.

### Surface & Background
- **Warm Cream** (`#f7f6f3`): Sidebar background, hover states, secondary surface. The system's most used non-white surface — a warm off-white that creates gentle depth.
- **Light Gray** (`#e9e9e7`): Border color for cards, dividers, input fields. The primary structural line color.
- **Hover Gray** (`#eae9e4`): Hover state for list items and sidebar navigation links.
- **Subtle Gray** (`#f1f1ef`): Very subtle surface tint for callout blocks, code backgrounds, and tag fills.

### Neutrals & Text
- **Primary Text** (`#37352f`): All headings, body copy, UI labels — the singular text color.
- **Secondary Text** (`#6b6b6b`): Descriptions, captions, metadata, placeholder text in muted contexts.
- **Placeholder** (`#9b9a97`): Input placeholders, empty state hints, very muted labels.
- **Disabled** (`#c4c4c1`): Disabled inputs, inactive navigation items, non-interactive text.

### Semantic
- **Red** (`#e03e3e`): Destructive actions, error states, red text/background block option.
- **Orange** (`#d9730d`): Warning states, orange text option.
- **Yellow** (`#dfab01`): Highlight/warning accent, yellow background block.
- **Green** (`#0f7b6c`): Success states, green text option, positive confirmation.
- **Blue** (`#0b6e99`): Info states, blue text option, link color in document content.
- **Purple** (`#6940a5`): Purple text option, creative accent in document context.

### Interactive
- **Link Blue** (`#0b6e99`): Inline hyperlink color within document content.
- **Focus Ring** (`rgba(35, 131, 226, 0.57)`): Keyboard focus ring on interactive elements — a muted blue that signals accessibility without disruption.
- **Selection** (`rgba(45, 170, 219, 0.3)`): Text selection highlight — a soft blue wash.

## 3. Typography Rules

### Font Family
- **Display / Heading**: `ui-serif`, fallback: `Georgia, "Times New Roman", Times, serif` — uses the browser's native serif for editorial weight in marketing display contexts
- **Body / UI**: `ui-sans-serif`, fallback: `-apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`
- **Monospace / Code**: `ui-monospace`, fallback: `SFMono-Regular, "SF Mono", Consolas, "Liberation Mono", Menlo, monospace`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero | ui-serif | 64px (4.00rem) | 700 | 1.10 (tight) | -0.5px | Serif authority for hero headlines |
| Display Large | ui-serif | 48px (3.00rem) | 700 | 1.15 | -0.3px | Secondary hero, section openers |
| Section Heading | ui-sans-serif | 32px (2.00rem) | 600 | 1.20 | -0.2px | Feature section titles |
| Sub-heading | ui-sans-serif | 24px (1.50rem) | 600 | 1.30 | -0.1px | Card headings, sub-sections |
| Card Title | ui-sans-serif | 18px (1.13rem) | 600 | 1.35 | normal | Feature card titles |
| Body Large | ui-sans-serif | 18px (1.13rem) | 400 | 1.60 (relaxed) | normal | Hero subtext, feature descriptions |
| Body | ui-sans-serif | 16px (1.00rem) | 400 | 1.60 (relaxed) | normal | Standard reading text |
| Button | ui-sans-serif | 14px (0.88rem) | 500 | 1.00 | normal | All button labels |
| Nav Link | ui-sans-serif | 14px (0.88rem) | 400 | 1.00 | normal | Navigation and footer links |
| Caption | ui-sans-serif | 13px (0.81rem) | 400 | 1.50 | normal | Metadata, small labels |
| Code | ui-monospace | 13px (0.81rem) | 400 | 1.70 (very relaxed) | normal | Inline code, code blocks |
| Small | ui-sans-serif | 12px (0.75rem) | 400 | 1.50 | normal | Tags, badges, fine print |

### Principles
- **Serif as editorial signal**: The serif display font is not decorative — it signals that Notion is a tool for serious written work. It connects the product to the tradition of documents, books, and long-form thinking.
- **Warmth over precision**: `#37352f` is used universally instead of `#000000`. Even at 12px, the warm near-black prevents the clinical, screen-blue coldness of pure black text.
- **Relaxed body rhythm**: Line-height 1.60 for body text is generous — it reflects the product's document heritage where reading comfort matters more than information density.
- **Weight restraint**: Headlines use 600–700, body uses 400. There is no ultra-heavy (800–900) display type — Notion's voice is confident, not loud.

## 4. Component Stylings

### Buttons

**Primary Dark**
- Background: `#000000`
- Text: `#ffffff`
- Padding: 8px 16px
- Radius: 4px
- Font: 14px ui-sans-serif weight 500
- Hover: `rgba(0,0,0,0.85)` background — softens very slightly
- Use: Primary CTA ("Get Notion free", "Try it free")

**Secondary Outlined**
- Background: `#ffffff`
- Text: `#37352f`
- Padding: 8px 16px
- Radius: 4px
- Border: `1px solid #e9e9e7`
- Font: 14px ui-sans-serif weight 500
- Hover: `#f7f6f3` background
- Use: Secondary actions, nav CTAs, "Log in"

**Ghost Text**
- Background: transparent
- Text: `#37352f`
- Padding: 6px 10px
- Radius: 4px
- Font: 14px ui-sans-serif weight 400
- Hover: `#f7f6f3` background
- Use: Tertiary actions, internal navigation links with button affordance

**Danger**
- Background: `#e03e3e`
- Text: `#ffffff`
- Padding: 8px 16px
- Radius: 4px
- Font: 14px ui-sans-serif weight 500
- Hover: darker red `#c73333`
- Use: Destructive confirmation actions

### Cards & Containers
- Background: `#ffffff`
- Border: `1px solid #e9e9e7`
- Radius: 8px
- Shadow: `rgba(15,15,15,0.05) 0px 1px 2px, rgba(15,15,15,0.1) 0px 0px 0px 1px`
- Hover: shadow intensifies to `rgba(15,15,15,0.1) 0px 4px 12px, rgba(15,15,15,0.1) 0px 0px 0px 1px`
- Padding: 16px–24px internal spacing

### Navigation
- Background: `rgba(255,255,255,0.95)` with `backdrop-filter: blur(12px)` — frosted glass sticky nav
- Links: ui-sans-serif 14px weight 400, `#37352f` text
- Hover: `#f7f6f3` background pill around link
- CTA: Primary dark button ("Get Notion free") right-aligned
- Secondary CTA: Ghost "Log in" beside primary
- Mobile: hamburger at 768px

### Inputs & Forms
- Background: `#ffffff`
- Border: `1px solid #e9e9e7`
- Radius: 4px
- Focus: `1px solid rgba(35,131,226,0.57)` + `0px 0px 0px 3px rgba(35,131,226,0.2)` ring
- Text: `#37352f`
- Placeholder: `#9b9a97`
- Label: `#37352f`, 14px ui-sans-serif weight 500, 4px margin-bottom

### Image Treatment
- Product screenshots with 8px radius, subtle ring shadow for containment
- Full-bleed editorial photography in hero sections — no border, no radius
- Feature illustrations use the warm palette and avoid harsh outlines
- Screenshot cards maintain consistent inner padding against white or cream backgrounds

### Distinctive Components

**Notion Block (Document Preview)**
- Mimics in-product document surface: `#ffffff` background, `#37352f` text, `ui-sans-serif` 16px
- Heading blocks use `ui-serif` weight 700 in the preview to show document hierarchy
- Block selection highlight: `rgba(45,170,219,0.3)` — the same blue wash as text selection

**Page Icon / Emoji Chip**
- `#f7f6f3` background, 32px × 32px, 6px radius
- Used as visual anchor for feature callouts

## 5. Layout Principles

### Spacing System
- Base unit: 8px
- Scale: 2px, 4px, 6px, 8px, 10px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px, 80px, 96px, 128px

### Grid & Container
- Max content width: 1200px (marketing), centered
- Single-column hero with centered text, max-width ~680px for headline copy
- Two-column feature layouts at desktop: screenshot + description
- Three-column use-case or testimonial grids
- Full-width sections for immersive product showcases
- Container horizontal padding: 24px on mobile, 48px on tablet, 80px on desktop

### Whitespace Philosophy
- **Breathing room as respect**: Notion treats whitespace not as waste but as cognitive rest — the empty space before a feature section is a pause that gives the next block more gravity.
- **Document lineage**: The vertical rhythm mirrors a well-typeset document, where section breaks are generous and content is never crowded. This ties the marketing to the product's core identity as a writing tool.
- **Lateral restraint**: Content never touches viewport edges without generous padding. Even on desktop, the max-width container keeps text at a comfortable reading width.

### Border Radius Scale
- Sharp (2px): Inline tags, small indicators
- Standard (4px): Buttons, inputs, tooltips — the workhorse
- Card (8px): Feature cards, content panels, product screenshots
- Large (12px): Hero illustration frames, modal containers
- Callout (4px): Document callout blocks, inline code spans

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, no border | Page background, body text, inline elements |
| Ring (Level 1) | `rgba(15,15,15,0.1) 0px 0px 0px 1px` | Subtle card containment, no shadow lift |
| Surface (Level 2) | `rgba(15,15,15,0.05) 0px 1px 2px, rgba(15,15,15,0.1) 0px 0px 0px 1px` | Default card elevation — barely visible lift |
| Raised (Level 3) | `rgba(15,15,15,0.1) 0px 4px 12px, rgba(15,15,15,0.1) 0px 0px 0px 1px` | Hovered cards, dropdown menus, popovers |
| Overlay (Level 4) | `rgba(15,15,15,0.1) 0px 8px 24px, rgba(15,15,15,0.12) 0px 0px 0px 1px` | Modals, dialogs, floating panels |
| Focus (Accessibility) | `0px 0px 0px 3px rgba(35,131,226,0.4)` | Keyboard focus ring on interactive elements |

**Shadow Philosophy**: Notion's shadow system is built on restraint and warmth — a principle of whispered elevation rather than dramatic depth. The base shadow color (`rgba(15,15,15,...)`) uses a warm near-black rather than pure `rgba(0,0,0,...)`, echoing the brand's text color philosophy. Every shadow is paired with a `0px 0px 0px 1px` ring shadow that acts as a structural border, preventing the floating-on-white phenomenon where shadows alone make edges look undefined. The overall effect is that cards and panels feel like physical paper stacked on a desk — present, grounded, and quiet.

## 7. Do's and Don'ts

### Do
- Use `#37352f` for all text — the warm near-black is Notion's most defining single value
- Use `#f7f6f3` for hover states, sidebars, and secondary surfaces — the warm cream is the only depth needed
- Use serif fonts for display headings — the editorial weight is core to the brand's document identity
- Pair shadows with ring borders: always add `rgba(15,15,15,0.1) 0px 0px 0px 1px` alongside any drop shadow
- Use dark (`#000000`) primary CTA buttons — restraint over accent color flash
- Maintain 1.60 line-height on body text — the generous spacing is intentional and brand-defining
- Use 4px radius for buttons and inputs, 8px for cards — the sizing distinction communicates UI hierarchy

### Don't
- Don't use pure `#000000` for body text — always `#37352f` to preserve the warm paper feel
- Don't introduce a bright accent color (blue, green, orange) for interactive elements — Notion's palette is intentionally near-monochrome on the marketing surface
- Don't use tight line-heights (below 1.5) on body text — it conflicts with the document-heritage identity
- Don't use large border-radius (16px+, pill shapes) on buttons — Notion's radius is modest and functional
- Don't use heavy drop shadows — maximum shadow opacity is `rgba(15,15,15,0.12)`, never dramatic
- Don't mix serif and sans-serif at the same typographic level — serifs are for display, sans-serifs for UI
- Don't use `#e9e9e7` as a background — it is a border/divider color only, too cold for surfaces
- Don't skip the ring shadow companion on cards — bare drop shadows without the 1px ring look unfinished

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <768px | Single column, hamburger nav, hero text to ~36px, stacked feature cards |
| Tablet | 768–1024px | 2-column layouts begin, nav partially expanded, screenshot + text side by side |
| Desktop | 1024–1280px | Full layout, 3-column grids, display hero at 64px |
| Large | >1280px | Max-width container centered, generous side margins at 80px+ |

### Touch Targets
- All buttons have minimum 36px height (typically 40px with 8px 16px padding)
- Navigation links have 44px touch target via surrounding padding
- Mobile nav links stack with 12px vertical gaps for thumb-friendly tap zones
- Form inputs maintain 40px minimum height on mobile

### Collapsing Strategy
- Display hero: 64px serif → 40px on mobile, weight maintained at 700
- Navigation: horizontal links + dual CTAs → hamburger with slide-down menu at 768px
- Feature grids: 2-column (screenshot + text) → single column, screenshot moves above text
- Testimonial grids: 3-column → 1-column scrollable
- Section padding: 96px vertical → 48px on mobile
- Max-width container: full 1200px → fluid with 24px side padding on mobile

### Image Behavior
- Product screenshots maintain 8px radius at all breakpoints
- Full-bleed hero photography fills the viewport width, scales via `object-fit: cover`
- Feature illustration frames collapse to full-width at mobile with preserved aspect ratio
- Screenshots within two-column layouts move above text copy on single-column collapse

## 9. Agent Prompt Guide

### Quick Color Reference
- Background: Pure White (`#ffffff`)
- Surface Secondary: Warm Cream (`#f7f6f3`)
- Text Primary: Warm Black (`#37352f`)
- Text Secondary: Gray (`#6b6b6b`)
- Text Muted: Light Gray (`#9b9a97`)
- Border: Warm Gray (`#e9e9e7`)
- CTA Button: Black (`#000000`)
- CTA Text: White (`#ffffff`)
- Focus Ring: Blue (`rgba(35,131,226,0.57)`)

### Example Component Prompts
- "Create a hero section on #ffffff background. Display headline at 64px ui-serif weight 700, line-height 1.10, letter-spacing -0.5px, color #37352f. Subtext at 18px ui-sans-serif weight 400, line-height 1.60, color #6b6b6b, max-width 580px centered. Primary CTA button: #000000 bg, #ffffff text, 4px radius, 8px 16px padding, 14px weight 500. Secondary CTA: #ffffff bg, #37352f text, 1px solid #e9e9e7, same dimensions, hover #f7f6f3."
- "Design a feature card: #ffffff background, 1px solid #e9e9e7 border, 8px radius. Shadow: rgba(15,15,15,0.05) 0px 1px 2px, rgba(15,15,15,0.1) 0px 0px 0px 1px. Card title at 18px ui-sans-serif weight 600, #37352f. Body at 16px weight 400, line-height 1.60, color #6b6b6b. 24px internal padding."
- "Build a sticky navigation: rgba(255,255,255,0.95) background, backdrop-filter blur(12px). Links at 14px ui-sans-serif weight 400, #37352f, hover background #f7f6f3 with 4px radius pill. Primary CTA 'Get Notion free': #000000 bg, #ffffff text, 4px radius, 8px 16px padding. 'Log in' ghost button beside it."
- "Create a form input: #ffffff background, 1px solid #e9e9e7 border, 4px radius, 8px 12px padding. Focus: 1px solid rgba(35,131,226,0.57) + 0px 0px 0px 3px rgba(35,131,226,0.2) ring. Text #37352f at 16px ui-sans-serif. Placeholder #9b9a97. Label above at 14px weight 500, #37352f, 4px margin-bottom."
- "Design a testimonial card: #ffffff bg, 8px radius, rgba(15,15,15,0.05) 0px 1px 2px + ring shadow. Quote text at 16px ui-sans-serif weight 400, line-height 1.60, #37352f. Author name at 14px weight 500, #37352f. Author role at 13px weight 400, #9b9a97. 24px padding."

### Iteration Guide
1. The single most important rule: always use `#37352f` for text, never `#000000` — the warm near-black is the brand's most defining decision and it must be universal
2. Background depth comes from exactly two surfaces: `#ffffff` (primary) and `#f7f6f3` (secondary/hover) — never introduce a third gray
3. Shadow always pairs a diffuse drop shadow with a `rgba(15,15,15,0.1) 0px 0px 0px 1px` ring border — solo drop shadows look unfinished in this system
4. Serif fonts are for display headings only; all UI, buttons, nav, and body text use ui-sans-serif — mixing them at the same level breaks the hierarchy
5. Primary buttons are `#000000` — never replace with a blue, green, or purple accent; the monochrome authority is intentional
6. Body line-height is 1.60 — do not tighten it; the generous reading rhythm is a product value statement
7. Border radius is deliberately modest: 4px for interactive components, 8px for cards — avoid anything above 12px to maintain the clean, document-like aesthetic
