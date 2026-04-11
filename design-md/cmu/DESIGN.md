# Design System Inspired by Carnegie Mellon University

## 1. Visual Theme & Atmosphere

Carnegie Mellon University's web presence carries the weight of an institution that helped invent the future — a design sensibility that balances deep academic tradition with a forward-looking, technically ambitious identity. The canvas is crisp white (`#ffffff`) anchored by Carnegie Red (`#c41230`), a bold crimson that commands authority without aggression. Red doesn't merely accent the page; per brand guidelines, it must dominate by volume or visual attention, making every CMU surface unmistakably, confidently itself. The overall atmosphere is that of a world-class research university presenting its work to the public: authoritative, structured, photographically rich, and quietly proud.

The typographic system pairs `Open Sans` — a clean, humanist sans-serif used for all body and UI text — with `Source Serif Pro`, a scholarly serif deployed at display sizes to signal tradition and intellectual weight. Together they create a controlled duality: modern clarity for reading, classical gravitas for headlines. Open Sans runs at Semibold for emphasis and Light for elegance; Source Serif Pro reaches its most dramatic at Black weight for large-scale statements. The combined effect is a university that respects its heritage without being imprisoned by it.

What makes CMU's design unmistakably itself is the combination of Carnegie Red as a structural color (not merely an accent), strong full-bleed photography that leads with faces and research imagery, and a no-nonsense grid that prioritizes information hierarchy over decorative flourish. The secondary Tartan and Campus color palettes — Gold Thread, Weaver Blue, Hornbostel Teal — are reserved for internal materials, keeping external communications focused and red-dominant.

**Key Characteristics:**
- Carnegie Red (`#c41230`) — structural dominant color, not merely an accent; must lead every composition
- Open Sans + Source Serif Pro pairing — humanist clarity meets academic tradition
- Full-bleed photography — human faces, research, campus life as primary visual content
- White canvas with red-anchored navigation and CTAs — institutional authority, high contrast
- 0px–4px border radius — sharp, structured, nothing decorative
- Subtle neutral shadows — depth through structure, not drama
- Tartan palette (`#fdb515`, `#043673`, `#008f91`) available as secondary accents for internal use only

## 2. Color Palette & Roles

### Primary
- **Carnegie Red** (`#c41230`): Primary brand color. Navigation backgrounds, CTA buttons, section accents, active states. Must dominate compositions externally — not a spot color but a structural presence.
- **Black** (`#000000`): Primary text, high-contrast headings, footer backgrounds, icon fills.
- **White** (`#ffffff`): Page canvas, card surfaces, text on dark/red backgrounds.

### Neutrals
- **Iron Gray** (`#6d6e71`): Secondary text, metadata, captions, muted UI labels. The workhorse neutral.
- **Steel Gray** (`#e0e0e0`): Borders, dividers, input fields, subtle surface differentiation. Structural line color.
- **Off White** (`#f5f5f5`): Alternate section backgrounds, subtle surface lift on white canvas.

### Secondary — Tartan Palette (internal/campaign use)
- **Scots Rose** (`#ef3a47`): Warm red-orange for internal accent materials; lighter complement to Carnegie Red.
- **Gold Thread** (`#fdb515`): Gold accent — highlights, award contexts, warm emphasis. Pairs with Carnegie Red.
- **Green Thread** (`#009647`): Success states, sustainability-themed content, positive indicators.
- **Teal Thread** (`#008f91`): Cool accent for data visualization, info states, teal-themed campaigns.
- **Blue Thread** (`#043673`): Deep navy for academic, research-focused sections; authority with depth.
- **Highlands Sky Blue** (`#007bc0`): Link color in body text, interactive UI elements, info contexts.

### Secondary — Campus Palette (internal/facilities use)
- **Machinery Hall Tan** (`#bcb49e`): Warm neutral for heritage-themed layouts and campus materials.
- **Kittanning Brick Beige** (`#e4dac4`): Light warm surface for historical content, print materials.
- **Hornbostel Teal** (`#1f4c4c`): Dark teal for department-level accent, architectural identity.
- **Weaver Blue** (`#182c4b`): Deep navy-blue for formal, institutional contexts.
- **Skibo Red** (`#941120`): Darker red variant for deep backgrounds and rich red contexts.

### Semantic
- **Success** (`#009647`): Positive states, confirmations, form validation success.
- **Error** (`#c41230`): Error states, validation failures — Carnegie Red doubles as the danger signal.
- **Info** (`#007bc0`): Informational banners, contextual tooltips.
- **Warning** (`#fdb515`): Gold Thread as warning — caution states, alert notices.

## 3. Typography Rules

### Font Family
- **Display / Heading**: `Source Serif Pro`, fallback: `Times New Roman, Times, Georgia, serif`
- **Body / UI**: `Open Sans`, fallback: `Helvetica Neue, Helvetica, Arial, sans-serif`
- **Signage / Fallback**: `Helvetica` — standard for wayfinding, identification signage

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero | Source Serif Pro | 56px (3.50rem) | 900 (Black) | 1.10 (tight) | -0.5px | Maximum institutional authority; "Birthplace of AI" scale |
| Display Large | Source Serif Pro | 42px (2.63rem) | 700 | 1.15 | -0.3px | Section opener headlines, campaign statements |
| Section Heading | Open Sans | 32px (2.00rem) | 700 | 1.20 | -0.2px | Feature section titles, department headers |
| Sub-heading | Open Sans | 24px (1.50rem) | 600 | 1.30 | normal | Card headings, sidebar titles, sub-sections |
| Card Title | Open Sans | 18px (1.13rem) | 600 | 1.35 | normal | News cards, faculty cards, event titles |
| Body Large | Open Sans | 18px (1.13rem) | 300 (Light) | 1.65 (relaxed) | 0.1px | Hero subtitles, intro paragraphs |
| Body | Open Sans | 16px (1.00rem) | 400 | 1.60 | normal | Standard body text, descriptions |
| Body Emphasis | Open Sans | 16px (1.00rem) | 600 | 1.60 | normal | Pull quotes, inline emphasis |
| Button | Open Sans | 14px (0.88rem) | 600 | 1.00 | 0.5px | All CTA and action buttons; slight tracking for formality |
| Nav Link | Open Sans | 14px (0.88rem) | 400–600 | 1.00 | normal | Top navigation items |
| Caption | Open Sans | 13px (0.81rem) | 400 | 1.50 | normal | Photo captions, event metadata |
| Small / Tag | Open Sans | 12px (0.75rem) | 600 | 1.40 | 0.5px | Labels, category tags, breadcrumbs |

### Principles
- **Serif for gravitas, sans for clarity**: Source Serif Pro at Black weight signals permanent, institutional truth. Open Sans handles everything operational. The division is strict — never mix these roles at the same hierarchy level.
- **Red as typographic anchor**: Key display text frequently appears on Carnegie Red backgrounds in white Open Sans, or as Carnegie Red text on white. Color is typography here.
- **Light weight as breathing room**: Open Sans Light (300) at large sizes creates elegance and prevents the institutional brand from feeling heavy-handed. It shows CMU is confident, not defensive.
- **Uppercase restraint**: Uppercase is used selectively for labels, tags, and navigation — never for body or display headings. When used, add `0.5px` letter-spacing for legibility.

## 4. Component Stylings

### Buttons

**Primary Red**
- Background: `#c41230`
- Text: `#ffffff`
- Padding: 10px 24px
- Radius: 2px
- Font: Open Sans 14px weight 600, letter-spacing 0.5px
- Hover: `#941120` (Skibo Red — darker)
- Use: Primary CTAs ("Apply Now", "Learn More", "Give")

**Secondary Outlined**
- Background: transparent
- Text: `#c41230`
- Padding: 10px 24px
- Radius: 2px
- Border: `2px solid #c41230`
- Font: Open Sans 14px weight 600, letter-spacing 0.5px
- Hover: `#c41230` background, `#ffffff` text
- Use: Secondary actions, paired beside primary CTAs

**White on Red (Inverse)**
- Background: `#ffffff`
- Text: `#c41230`
- Padding: 10px 24px
- Radius: 2px
- Font: Open Sans 14px weight 600, letter-spacing 0.5px
- Hover: `rgba(255,255,255,0.9)` background
- Use: CTAs placed inside Carnegie Red section backgrounds

**Ghost Dark**
- Background: transparent
- Text: `#000000`
- Padding: 8px 16px
- Radius: 2px
- Border: `1px solid #6d6e71`
- Font: Open Sans 14px weight 400
- Hover: `#f5f5f5` background
- Use: Tertiary/utility actions in neutral contexts

### Cards & Containers
- Background: `#ffffff`
- Border: `1px solid #e0e0e0`
- Radius: 0px–4px (sharp to near-sharp)
- Shadow: `rgba(0,0,0,0.08) 0px 2px 8px`
- Hover: shadow lifts to `rgba(0,0,0,0.14) 0px 4px 16px`, border color shifts to `#c41230`
- Red top-border accent: `4px solid #c41230` on featured cards — a CMU-signature component treatment

### Navigation
- Background: `#c41230` (primary nav bar in Carnegie Red)
- Link text: `#ffffff`, Open Sans 14px weight 400
- Hover: `rgba(0,0,0,0.15)` overlay on link — darkens the red beneath the link
- Active/current: `rgba(0,0,0,0.25)` background on link pill
- Secondary utility bar: `#000000` background, `#ffffff` text at 12px
- CTA "Give" button: `#fdb515` (Gold Thread) background, `#000000` text — distinctive gold donate CTA
- Mobile: hamburger at 768px, full-screen dropdown in Carnegie Red

### Inputs & Forms
- Background: `#ffffff`
- Border: `1px solid #e0e0e0`
- Radius: 2px
- Focus: `2px solid #c41230` border — red focus ring is on-brand
- Text: `#000000`
- Placeholder: `#6d6e71`
- Label: `#000000`, Open Sans 14px weight 600, 6px margin-bottom
- Error state border: `2px solid #c41230` (same as focus — red signals both attention and error)

### Image Treatment
- Full-bleed hero photography at 100vw, `object-fit: cover`, no border-radius
- News and feature cards use `4:3` or `16:9` aspect ratio photos with 0px radius, flush to card edge
- Faculty/profile photos: circle crop (`border-radius: 50%`) at 80px–120px diameter
- Photo captions: Open Sans 13px weight 400, `#6d6e71`, 8px top margin
- Carnegie Red overlay option: `rgba(196,18,48,0.75)` photo overlay for text-on-image sections

### Distinctive Components

**Red Banner / Alert Strip**
- Background: `#c41230`
- Text: `#ffffff`, Open Sans 14px weight 600
- Full-width, 40px height, center-aligned
- Used for emergency alerts, important announcements

**Tartan Accent Bar**
- 4px horizontal rule in `#c41230` above section headings
- Signals a new major section — a structural divider with brand identity

**Stat / Highlight Block**
- Large number: Source Serif Pro 56px weight 900, `#c41230`
- Label: Open Sans 14px weight 600, `#000000`
- Used for research impact metrics, rankings, enrollment figures

## 5. Layout Principles

### Spacing System
- Base unit: 8px
- Scale: 4px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px, 80px, 96px, 128px

### Grid & Container
- Max content width: 1280px, centered
- 12-column grid with 24px gutters
- Hero sections: full-viewport-width, max content 960px centered
- Feature sections: 2-column (photo + text) or 3-column card grids
- News/events: 3–4 column card grid at desktop
- Container horizontal padding: 16px mobile, 32px tablet, 64px desktop
- Red-background sections span full width; content inside stays 1280px max

### Whitespace Philosophy
- **Institutional structure over decorative space**: CMU's layout prioritizes information hierarchy. Whitespace is functional — it separates sections and establishes reading order — not atmospheric. The design is content-dense by academic convention.
- **Photography as the primary breathing room**: Large hero and feature images provide visual relief. The images do the atmospheric work that whitespace does in more minimal systems.
- **Section cadence**: White content sections alternate with Carnegie Red full-width sections, creating a rhythmic red-white-red progression that keeps Carnegie Red dominant by attention even when white wins by area.

### Border Radius Scale
- None (0px): Red banner sections, full-bleed cards, navigation, table cells
- Minimal (2px): Buttons, inputs, form elements — just enough to prevent harshness
- Standard (4px): Content cards, feature panels, image containers
- Circle (50%): Profile/faculty portrait photos

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, no border | Page background, red section backgrounds |
| Ring (Level 1) | `1px solid #e0e0e0` border only | Default card containment, no lift |
| Surface (Level 2) | `rgba(0,0,0,0.08) 0px 2px 8px` | Standard news cards, feature panels |
| Raised (Level 3) | `rgba(0,0,0,0.14) 0px 4px 16px` | Hover state cards, dropdown menus |
| Overlay (Level 4) | `rgba(0,0,0,0.20) 0px 8px 32px` | Modals, sticky nav on scroll |
| Focus (Accessibility) | `2px solid #c41230` + `0px 0px 0px 4px rgba(196,18,48,0.25)` | Keyboard focus ring — brand-red focus |

**Shadow Philosophy**: CMU's elevation system uses clean, neutral shadows that convey institutional solidity without theatrical depth. Shadow colors are pure `rgba(0,0,0,...)` — no tinting — keeping the focus on Carnegie Red as the only chromatic presence. Elevation is used functionally: cards lift on hover to signal interactivity, dropdowns float above content, and modals use maximum shadow to separate from page context. The system is deliberately modest; the brand's authority comes from color and typography, not from simulated physical depth.

## 7. Do's and Don'ts

### Do
- Use Carnegie Red (`#c41230`) as the dominant structural color — in navigation, primary buttons, section backgrounds, and accent bars
- Pair Open Sans for all body and UI text; reserve Source Serif Pro for display headlines only
- Apply the 4px red top-border accent to featured cards — this is the signature CMU card treatment
- Use full-bleed photography at hero and feature scale — images should span containers without border-radius
- Keep button radius at 2px — just enough to soften without going casual
- Use `#941120` (Skibo Red) for button hover states — darker red, same family, no hue shift
- Use Gold Thread (`#fdb515`) exclusively for the "Give" / donate CTA — it is the only non-red, non-neutral button color permitted externally

### Don't
- Don't use Tartan or Campus palette colors as primary colors in external-facing materials — they are internal/campaign accents only
- Don't use Source Serif Pro for body text, UI labels, or buttons — it belongs only at display sizes
- Don't use large border-radius (8px+) on buttons or cards — the sharp edge signals institutional precision
- Don't use colored shadows — always `rgba(0,0,0,...)` neutrals; Carnegie Red is the only chromatic element
- Don't place Carnegie Red text on non-white or non-light-gray backgrounds unless it's a dedicated brand context — legibility and accessibility must be maintained
- Don't use Open Sans Light (300) at sizes below 18px — it becomes illegible at small sizes, use Regular (400) instead
- Don't dilute Carnegie Red with opacity — use the full `#c41230` on solid surfaces; semi-transparent reds feel weak
- Don't use Scots Rose (`#ef3a47`) as a Carnegie Red substitute — it is a secondary tartan color, not a brand primary

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <576px | Single column, hamburger nav, hero text to 32px, stacked cards |
| Small Tablet | 576–768px | 2-column card grids begin, partial nav links |
| Tablet | 768–1024px | Full 2-column feature layouts, expanded navigation |
| Desktop | 1024–1280px | Full 3-column grids, all nav visible, 56px hero display |
| Large | >1280px | Max-width 1280px centered, generous side margins |

### Touch Targets
- All buttons minimum 44px height (10px 24px padding achieves this)
- Navigation links in mobile menu: 48px minimum touch target height
- Card tappable areas span the full card surface (`cursor: pointer`, full `<a>` wrapping)
- Profile photo circles at minimum 80px diameter for touch-friendly interaction

### Collapsing Strategy
- Display hero: Source Serif Pro 56px Black → 32px at mobile, weight maintained
- Navigation: Full Carnegie Red nav bar → hamburger button at 768px, full-screen red dropdown panel
- Feature grids: 3-column cards → 2-column → single-column stacked
- 2-column feature layout (photo + text): side-by-side → photo above, text below
- Stat blocks: horizontal row → 2-column grid → single column
- Section vertical padding: 96px → 64px → 40px across breakpoints

### Image Behavior
- Hero images: `width: 100%; object-fit: cover; aspect-ratio: 16/9` (desktop), `4/3` (mobile)
- Feature card images: `aspect-ratio: 4/3`, flush to card edges at all breakpoints
- Faculty portraits: circle crop maintains at all sizes; scales from 120px desktop to 80px mobile
- Photography overlays (`rgba(196,18,48,0.75)`) are always tested for WCAG AA text contrast on white text

## 9. Agent Prompt Guide

### Quick Color Reference
- Background: White (`#ffffff`)
- Surface Secondary: Off White (`#f5f5f5`)
- Text Primary: Black (`#000000`)
- Text Secondary: Iron Gray (`#6d6e71`)
- Brand Dominant: Carnegie Red (`#c41230`)
- Button Primary BG: Carnegie Red (`#c41230`)
- Button Primary Text: White (`#ffffff`)
- Button Hover: Skibo Red (`#941120`)
- Nav Background: Carnegie Red (`#c41230`)
- Border: Steel Gray (`#e0e0e0`)
- Gold CTA: Gold Thread (`#fdb515`)
- Link / Info: Highlands Sky Blue (`#007bc0`)

### Example Component Prompts
- "Create a hero section on #ffffff background. Headline at 56px Source Serif Pro weight 900, line-height 1.10, letter-spacing -0.5px, color #000000. Subtext at 18px Open Sans weight 300, line-height 1.65, color #6d6e71, max-width 680px. Carnegie Red CTA button (#c41230, #ffffff text, 2px radius, 10px 24px padding, Open Sans 14px weight 600, letter-spacing 0.5px). Hover darkens to #941120."
- "Design a news card: #ffffff background, 1px solid #e0e0e0 border, 4px radius, 4px solid #c41230 top border. Shadow: rgba(0,0,0,0.08) 0px 2px 8px. 4:3 image flush at top, no radius. Card title 18px Open Sans weight 600, #000000. Body 16px weight 400, #6d6e71, line-height 1.60. 20px internal padding."
- "Build Carnegie Red navigation: #c41230 background full-width. Links Open Sans 14px weight 400, #ffffff, hover rgba(0,0,0,0.15) background. Gold 'Give' button (#fdb515 background, #000000 text, Open Sans 14px weight 600, 2px radius, 8px 16px padding) right-aligned."
- "Create a stat highlight block: large number at 56px Source Serif Pro weight 900, #c41230. Label below at 14px Open Sans weight 600, #000000, letter-spacing 0.5px uppercase. Center-aligned on white background, 48px top/bottom padding."
- "Design a form: #ffffff background. Label 14px Open Sans weight 600, #000000, 6px margin-bottom. Input: 1px solid #e0e0e0, 2px radius, 10px 12px padding, 16px Open Sans, #000000 text, #6d6e71 placeholder. Focus: 2px solid #c41230 border."

### Iteration Guide
1. Carnegie Red (`#c41230`) must dominate every composition — if it doesn't appear in the navigation, a major button, or a section background, the design is off-brand
2. Source Serif Pro Black (weight 900) for display headlines only; Open Sans for all body, UI, and button text — never swap these roles
3. The signature card treatment is a `4px solid #c41230` top border on white cards with neutral shadow — always apply this to featured content cards
4. Button hover is always Skibo Red (`#941120`) — a darker red, never a different hue
5. Gold Thread (`#fdb515`) is reserved exclusively for the "Give"/donate CTA — never use it as a general accent
6. Shadows are pure neutral `rgba(0,0,0,...)` — no tinting; Carnegie Red is the only chromatic force in the system
7. Border radius stays at 0px–4px — anything above 4px reads as casual/consumer and breaks institutional authority
8. Full-bleed photography with no border-radius at hero and feature scale — images are structural, not decorative inserts
