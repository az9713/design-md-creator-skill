# DESIGN.md Specification — Reverse-Engineered from 58 Files

This document reverse-engineers the implicit specification behind the DESIGN.md format as used by the `getdesign.md` service. It is derived from analysis of 58 brand design system files covering consumer apps, developer tools, automotive, fintech, AI platforms, and enterprise software.

---

## 1. Document-Level Structure

### Title

Every file begins with a single H1 title on line 1:

```
# Design System Inspired by {BrandName}
```

The `{BrandName}` matches the brand's common name (e.g., "Stripe", "Apple", "Wise"), not a slug.

### Section Count and Numbering

The canonical form contains **exactly 9 numbered sections**, using `##` headings with the pattern `## N. Section Name`. Three exceptional files contain 10 sections (see §10 below).

### Section Order

| # | Section Name |
|---|-------------|
| 1 | Visual Theme & Atmosphere |
| 2 | Color Palette & Roles |
| 3 | Typography Rules |
| 4 | Component Stylings |
| 5 | Layout Principles |
| 6 | Depth & Elevation |
| 7 | Do's and Don'ts |
| 8 | Responsive Behavior |
| 9 | Agent Prompt Guide |

No other top-level sections appear in standard files. Every section uses `##` level; subsections within use `###`.

---

## 2. Section Specifications

### Section 1 — Visual Theme & Atmosphere

**Structure:**
1. One to two long prose paragraphs describing the visual atmosphere, emotional tone, and brand identity
2. A third paragraph (sometimes merged with the second) describing typography and spacing philosophy
3. Closes with a `**Key Characteristics:**` bold label followed by a bullet list

**Key Characteristics list:**
- Typically 6–9 bullets
- Each bullet is a concise phrase (not a sentence) in the form: `{element} — {value or descriptor}`
- Covers: primary accent color, background, key font, weight/size choices, a distinctive interaction pattern, radius philosophy, and a design philosophy statement

**Example format:**
```markdown
## 1. Visual Theme & Atmosphere

{Two to three paragraphs of prose atmosphere description}

**Key Characteristics:**
- Accent color: `#hex` — brief descriptor
- Background: description
- Font family at size/weight — descriptor
- Interaction or animation pattern
- Border radius philosophy
- Design philosophy statement
```

---

### Section 2 — Color Palette & Roles

**Structure:**
Multiple `###` subsections grouping colors by role.

**Common subsection names (in typical order):**
1. `### Primary` or `### Primary Brand`
2. `### Secondary & Accent` or `### Interactive`
3. `### Surface & Background` or `### Surface & Borders`
4. `### Neutrals & Text` or `### Text & Neutrals`
5. `### Semantic` or `### Semantic & Status` (sometimes `### Functional`)
6. `### Gradient System` or `### Shadows` (optional, brand-specific)

Subsection names vary by brand; the grouping logic is preserved but heading text adapts to the brand's palette structure.

**Color Entry Format:**

```markdown
- **Color Name** (`#rrggbb`): Role description and/or CSS variable name
```

Variants include:
- `rgba()` values: `- **Name** (\`rgba(r, g, b, a)\`): description`
- Multiple formats on one line: `- **Name** (\`#hex\` / \`hsl(...)\`): description`
- CSS variable association: `- **Name** (\`#hex\`): \`--css-var-name\`, role`
- Some files use `oklab()` or `lch()` for perceptual color spaces (rare)

**Conventions:**
- Bold the color name
- Hex value in backticks inside parentheses
- Colon-space before role description
- Pure black (`#000000`) and pure white (`#ffffff`) are rarely used; near-black and off-white are standard
- Every file defines a primary background, a primary text color, and at least one accent/brand color

---

### Section 3 — Typography Rules

**Structure:**
1. `### Font Family` (or `### Font Families`) — prose list of fonts
2. `### Hierarchy` — markdown table
3. `### Principles` — bullet list

**Font Family subsection:**
```markdown
### Font Family

- **Display**: `FontName`, fallback: `system-ui, sans-serif`
- **Body / UI**: `FontName`, fallbacks: `Helvetica, Arial`
```

Proprietary fonts (e.g., "Wise Sans", "Aktiv Grotesk", "NouvelR") are listed first with generic fallbacks. Inter, Geist, and system-ui are the most common fallbacks.

**Hierarchy Table Schema:**

Standard 7-column schema:

```markdown
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
```

- **Role**: semantic label (e.g., "Display Hero", "Section Heading", "Body", "Button", "Caption", "Small")
- **Font**: font family name (matches font defined in Font Family subsection)
- **Size**: px value with rem equivalent in parentheses, e.g., `96px (6.00rem)`
- **Weight**: numeric (100–900), occasionally named (e.g., "Bold")
- **Line Height**: decimal (e.g., `1.20`) or descriptor (e.g., `0.85 (ultra-tight)`)
- **Letter Spacing**: px value or `normal` or `0`
- **Notes**: OpenType features, transformation, brand-specific notes

**Variants:**
- Some single-font systems omit the `Font` column
- Stripe adds a `Features` column for OpenType feature-settings (`ss01`, `tnum`)
- Abbreviated files may condense to 5–6 rows

**Typical role taxonomy (top to bottom):**
1. Display Mega / Display Hero (largest, 64px–320px)
2. Display / Hero (48px–96px)
3. Section Heading / H2 (32px–48px)
4. Sub-heading / H3 (24px–32px)
5. Card Title / Feature Title (18px–26px)
6. Body / Body Semibold (14px–18px)
7. Button (14px–18px)
8. Caption / Label (12px–14px)
9. Small / Meta (10px–12px)

**Principles subsection:**
3–6 bullets, each starting with a **bold label**: descriptive rule:

```markdown
### Principles
- **Label**: explanation of the typographic principle
- **Label**: explanation
```

---

### Section 4 — Component Stylings

**Structure:**
Multiple `###` subsections, one per component type. Each component subsection contains named variants with bullet-list specs.

**Standard subsections (always present in full files):**

1. `### Buttons`
2. `### Cards & Containers`
3. `### Navigation`
4. `### Inputs & Forms` (or `### Inputs`)

**Optional/brand-specific subsections (present in many files):**

5. `### Image Treatment`
6. `### Badges / Tags` (or `### Badges`)
7. `### Links`
8. `### Distinctive Components` (for brand-unique UI patterns)

**Variant format within each component subsection:**

```markdown
### Buttons

**Primary {Adjective}**
- Background: `#hex`
- Text: `#hex`
- Padding: top-bottom left-right
- Radius: value
- Font: descriptor
- Hover: description
- Active: description (sometimes)
- Focus: description (sometimes)
- Use: context note

**Secondary {Adjective}**
- ...
```

Variant names are bold `**{VariantName}**` inline headers (not `####`). Each variant is a bullet list. The bullet list typically includes: Background, Text color, Padding, Radius, Font, Hover state. Border, Shadow, and active/focus states are included when notable.

**Common button variant names:**
- Primary (or Primary CTA, Primary White, Primary Dark)
- Secondary (or Secondary Subtle, Secondary Outline)
- Ghost / Outlined
- Tertiary / Text Link
- Destructive / Danger

---

### Section 5 — Layout Principles

**Structure:**
1. `### Spacing System`
2. `### Grid & Container`
3. `### Whitespace Philosophy`
4. `### Border Radius Scale`

**Spacing System:**

```markdown
### Spacing System
- Base unit: 8px
- Scale: 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 96px
```

**Universal rule: every single DESIGN.md file states "Base unit: 8px".**

The scale lists the values actually used in the design, not a theoretical scale. Some files list 15–20+ values (dense systems); others list 6–8 values (sparse systems).

**Grid & Container:**

Prose or bullets describing:
- Max content width (typically 1200px–1440px)
- Column count at desktop (12 or custom)
- Gutter width
- Container padding
- Layout patterns (full-bleed sections, centered content, two-column, etc.)

**Whitespace Philosophy:**

2–4 bullets or short prose describing the brand's spatial philosophy (generous/sparse, grid discipline, use of negative space as a design element, etc.).

**Border Radius Scale:**

Three formats are used:

*Format A — Bullet list (most common):*
```markdown
### Border Radius Scale
- Sharp (0px): Inputs, code blocks
- Standard (4px): Tags, chips
- Card (8px): Cards, panels
- Large (16px): Feature sections
- Pill (9999px): Buttons, avatars
```

*Format B — Two-column table (ferrari, renault, tesla, others):*
```markdown
| Value | Context |
|-------|---------|
| 0px | Inputs, borders |
| 4px | Tags, badges |
```

*Format C — Token table (sanity):*
```markdown
| Token | Value | Usage |
|-------|-------|-------|
| --radius-sm | 4px | Tags |
```

---

### Section 6 — Depth & Elevation

**Structure:**
1. Elevation table
2. `**Shadow Philosophy**` prose paragraph

**Elevation Table Schema:**

```markdown
| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow, no border | Default page background |
| Surface (Level 1) | `box-shadow: ...` or border | Cards, containers |
| Raised (Level 2) | `box-shadow: ...` | Dropdowns, popovers |
| Overlay (Level 3) | `box-shadow: ...` | Modals, dialogs |
| Focus (Accessibility) | ring or outline | Keyboard focus states |
```

- Typical tables have 3–5 rows
- Row count varies by how many elevation levels the brand actually uses
- "Flat" is always Level 0
- Focus/accessibility row appears in accessibility-conscious files

**Shadow Philosophy paragraph:**

Always formatted as a bold label followed by prose:

```markdown
**Shadow Philosophy**: {One to three sentences explaining the brand's approach to elevation — whether it uses hard shadows, diffuse shadows, colored shadows, no shadows (opacity-based borders only), or neumorphic/glassmorphic techniques.}
```

This paragraph is the only required prose in Section 6. It is always present in full files.

---

### Section 7 — Do's and Don'ts

**Structure:**
Two subsections with bullet lists.

```markdown
## 7. Do's and Don'ts

### Do
- {Prescriptive rule in imperative voice}
- {Rule}
...

### Don't
- {Prohibitive rule starting with "Don't" or "Never" or "Avoid"}
- {Rule}
...
```

**Conventions:**
- 6–10 bullets per subsection (8 is most common)
- Do rules are prescriptive imperatives: "Use X for Y", "Apply Z to all W"
- Don't rules are prohibitive: "Don't use X", "Never apply Y to Z", "Avoid W"
- Rules cross-reference the brand's most distinctive design decisions
- Rules mirror the Key Characteristics from Section 1 — reinforcing what makes the brand distinctive

---

### Section 8 — Responsive Behavior

**Structure:**
1. `### Breakpoints`
2. `### Touch Targets`
3. `### Collapsing Strategy`
4. `### Image Behavior`

**Breakpoints Table Schema:**

```markdown
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <576px | Single column, nav collapses |
| Tablet | 576–992px | 2-column layouts begin |
| Desktop | 992–1440px | Full layout |
| Large | >1440px | Expanded spacing |
```

- Column header variants: "Behavior" instead of "Key Changes" (nvidia, sanity); "Breakpoint" instead of "Name" (some files)
- 3–7 rows depending on how many breakpoints the brand specifies
- Some files use Tailwind breakpoint names: sm, md, lg, xl, 2xl
- Replicate notes "No explicit breakpoints detected" — abbreviated form

**Touch Targets subsection:**
Bullets specifying minimum tap target sizes (typically 44px height minimum), button padding for touch, mobile-specific adjustments.

**Collapsing Strategy subsection:**
Bullets describing how each major layout element collapses across breakpoints (nav → hamburger, multi-column → single-column, large type scaling down, etc.).

**Image Behavior subsection:**
Bullets describing how images/media respond to viewport changes (aspect ratio behavior, full-width at mobile, lazy loading notes, etc.).

---

### Section 9 — Agent Prompt Guide

**Structure:**
1. `### Quick Color Reference`
2. `### Example Component Prompts`
3. `### Iteration Guide`

This section is specifically designed for AI agents consuming the DESIGN.md.

**Quick Color Reference:**

Bullet list of key color roles as natural-language references:

```markdown
### Quick Color Reference
- Background: {descriptor} (`#hex`)
- Text Primary: {descriptor} (`#hex`)
- Text Secondary: {descriptor} (`rgba(...)`)
- Accent: {Brand Name} {color name} (`#hex`)
- Button BG: {descriptor} (`#hex`)
- Button Text: {descriptor} (`#hex`)
- Secondary: {descriptor} (`#hex`)
```

Typically 5–10 bullets. Color values in backticks. Format varies slightly but always includes background, primary text, and accent/CTA.

**Example Component Prompts:**

Bulleted list of 2–5 quoted multi-sentence prompts demonstrating how to invoke the design system:

```markdown
### Example Component Prompts
- "Create a hero section: {specific technical instructions using the design system values}"
- "Build a card: {specific technical instructions}"
- "Design a form: {specific technical instructions}"
```

Each prompt string:
- Is enclosed in double quotes
- References specific hex values, font names, sizes, weights, and radii from earlier sections
- Is written in imperative voice addressed to an AI agent
- Covers a distinct component type (hero, card, navigation, form, badge)

**Iteration Guide:**

Numbered list (occasionally bullet list) of the 5–10 most important rules for maintaining brand consistency when iterating:

```markdown
### Iteration Guide
1. {Most important brand rule — usually the most distinctive typographic or color decision}
2. {Second rule}
...
```

Some files retitle this subsection with a more specific label, e.g.:
- "When refining existing screens generated with this design system:"
- "Refinement Checklist:"
- "Design Tokens Quick Reference:"

---

## 3. Universal Constants

These values appear in **every** analyzed file without exception:

| Constant | Value |
|----------|-------|
| Spacing base unit | 8px |
| Document title format | `# Design System Inspired by {Brand}` |
| Section count (canonical) | 9 |
| Elevation table columns | Level, Treatment, Use |
| Breakpoints table columns | Name (or variant), Width, Key Changes (or variant) |
| Typography table min columns | Role, Size, Weight, Line Height, Letter Spacing |
| Do's and Don'ts subsections | `### Do` and `### Don't` |
| Shadow Philosophy label | `**Shadow Philosophy**:` (bold, inline) |

---

## 4. Quality Tiers

Files range from ~90 lines (abbreviated) to ~330+ lines (full). Quality correlates with subsection completeness.

### Full Tier (~200–330+ lines)

All 9 sections present with all subsections. Section 4 contains 4–6+ component subsections including Inputs and Distinctive Components. Typography table has 8–12 rows. Do's and Don'ts have 8–10 bullets each.

Examples: airbnb, apple, stripe, ferrari, lamborghini, shopify, nvidia, raycast, renault

### Standard Tier (~150–200 lines)

All 9 sections present. Section 4 may omit Inputs or Distinctive Components. Typography table has 6–9 rows. Do's and Don'ts have 6–8 bullets each.

Examples: figma, ibm, hashicorp, mongodb, uber, voltagent, warp

### Abbreviated Tier (~90–160 lines)

All 9 sections present but several are compressed. Section 4 may have only 2–3 component subsections. Section 5's Border Radius Scale and Section 8 may be single-sentence summaries. Section 9's Example Prompts may have only 1–2 entries.

Examples: airtable, coinbase, intercom, kraken, miro, webflow, revolut, wise, replicate

---

## 5. Optional and Extended Sections

Three types of optional sections appear in a minority of files:

### Interaction & Motion (Section 7 in extended files)

Inserted between standard Section 6 (Depth & Elevation) and standard Section 7 (Do's and Don'ts), shifting subsequent sections to 8 and 9.

Present in: **cursor**, **opencode.ai**

Structure:
- `### Animation Principles` — bullet list of easing/duration rules
- `### Transition Tokens` — table or bullets with duration/easing values
- `### Micro-interactions` — bullet list of hover, focus, active, loading states

### Accessibility & States (Section 8 in extended files)

Inserted between standard Section 7 (Do's and Don'ts) and standard Section 8 (Responsive Behavior), shifting Responsive Behavior to Section 9.

Present in: **notion**

Structure:
- `### Focus States` — bullet list of focus ring specifications
- `### Color Contrast` — WCAG compliance notes
- `### Interactive States` — table of component state colors

### Extended Responsive Behavior

nvidia appends an additional `## 8. Responsive Behavior (Extended)` section immediately after the standard Section 8, covering typography scale tables across breakpoints and dark/light mode strategy.

---

## 6. Structural Conventions

### Heading Hierarchy

| Level | Usage |
|-------|-------|
| `#` | Document title only (one per file) |
| `##` | Numbered sections (9 canonical) |
| `###` | Subsections within each section |
| `####` | Not used; component variants use `**Bold inline headers**` instead |

### Inline Code Formatting

- Color values: always in backticks — `` `#hex` ``, `` `rgba(r,g,b,a)` ``
- CSS property values: in backticks — `` `box-shadow: 0 4px 16px rgba(...)` ``
- Font names: in backticks — `` `Inter` ``, `` `GeistMono` ``
- CSS variable names: in backticks — `` `--color-accent` ``

### Prose Style

- First person is never used
- Technical and declarative voice throughout
- Section 1 uses the most literary/atmospheric language
- Sections 2–8 are strictly technical
- Section 9 switches to instructional/imperative voice

### Table Formatting

- Standard GitHub-flavored Markdown tables
- Column separators are aligned with spaces (not required but common)
- Tables are used for: typography hierarchy, depth/elevation, breakpoints
- Bullet lists are used for: color palette entries, component specs, Do's/Don'ts, border radius scale (usually), spacing scale

---

## 7. Inferred Field Vocabulary

### Color Name Conventions

Color names are descriptive, not semantic. They combine:
- A descriptor: "Dark", "Light", "Deep", "Bright", "Muted", "Warm", "Cool", "Pure", "Soft"
- A color: "Black", "White", "Green", "Blue", "Purple", "Orange", "Gray", "Teal"
- Or a brand proper noun: "Stripe Purple", "Wise Green", "Claude Terracotta", "Ferrari Red"

### Typography Role Names

Standard display roles: "Display Mega", "Display Hero", "Hero", "Section Heading", "Sub-heading"
Standard reading roles: "Body", "Body Semibold", "Caption", "Label", "Small", "Meta"
Standard UI roles: "Button", "Nav Link", "Input", "Badge", "Code"
Brand-specific roles: "Manifesto", "Eyebrow", "Quote", "Stat", "Feature Title", "Alt Heading"

### Elevation Level Names

Canonical progression (not all levels appear in all files):
- Level 0: Flat / Default / No elevation
- Level 1: Surface / Subtle / Ring
- Level 2: Raised / Card / Elevated
- Level 3: Overlay / Float / Dropdown
- Level 4: Modal / Dialog / Overlay
- Special: Focus (accessibility ring, always last)

### Shadow Philosophy Vocabulary

Common architectural approaches referenced:
- "No box-shadows — depth through border opacity only" (common in dark/minimal systems)
- "Single-axis diffuse shadow" (common in light/card-based systems)
- "Colored shadows matching the brand accent" (uncommon, used in vibrant systems)
- "Layered elevation" (enterprise/dashboard systems)
- "Ambient + key light model" (premium/luxury brands)

---

## 8. Brand Archetype Patterns

Based on analysis, DESIGN.md files cluster into recognizable archetypes with shared structural tendencies:

### Dark Technical (cursor, x.ai, elevenlabs, voltagent, warp, resend)
- Section 1: Near-black background, monospace or geometric sans, minimal color
- Section 2: Single accent on dark canvas, opacity-based borders
- Section 6: Elevation through border opacity, no shadows
- Section 7 Don'ts: "Don't add color", "Don't use shadows"

### Luxury Automotive (ferrari, lamborghini, bmw, tesla, renault)
- Section 1: Cinematic/editorial atmosphere, dramatic typography
- Section 3: Proprietary fonts at extreme weights, tight or expansive tracking
- Section 5: Full-viewport layouts, border radius tables instead of bullet lists
- Section 7: "Don't compromise with mid-range aesthetics"

### Fintech/Crypto (stripe, coinbase, wise, revolut, kraken, binance)
- Section 2: Trust-signaling palette (blues, greens), semantic color for states
- Section 3: Weight diversity — thin for elegance, bold for numbers
- Section 4: Extensive form component specifications
- Section 6: Subtle elevation for card-based UIs

### Developer Platform (vercel, supabase, hashicorp, expo, ollama, replicate)
- Section 1: Code-first, monochrome or minimal accent
- Section 3: Monospace in prominent roles, tight letter-spacing
- Section 4: Code blocks and terminal components
- Section 9: Iteration guide emphasizes code conventions

### AI/ML Product (claude, cohere, mistral.ai, opencode.ai, together.ai, minimax)
- Section 1: Gradient or warm/cool contrast, signal of intelligence
- Section 4: Distinctive components include chat interfaces or model comparison
- Section 9: Prompts reference agentic contexts

---

## 9. Inferring the Authoring Spec

Based on the 58 files, the following rules can be inferred about how DESIGN.md files are authored:

1. **The 9-section structure is mandatory.** Every section must be present, even if abbreviated. Section omission does not occur.

2. **Section order is fixed.** No standard file reorders the 9 sections.

3. **The `## N. Name` heading format is mandatory.** The number, period, and section name must match the canonical list exactly.

4. **Every color value must be in backticks.** There are no exceptions to inline code formatting for color values.

5. **The typography table must have at minimum: Role, Size, Weight, Line Height, Letter Spacing.** The Font column is near-universal; Notes is standard in full files.

6. **The elevation table must have exactly three columns: Level, Treatment, Use.** Column names vary slightly in abbreviated files but the three-column schema is universal.

7. **The breakpoints table must have at minimum: a name column, a width column, and a behavior column.**

8. **`**Shadow Philosophy**:` is a required prose paragraph in Section 6.** It explains the philosophical rationale, not just the technical implementation.

9. **The `### Iteration Guide` must be a numbered list.** This is the most AI-agent-specific section and its numbered format signals ordered priority.

10. **`**Key Characteristics:**` in Section 1 is a required bullet list.** It summarizes the design system for rapid scanning.

11. **Do's and Don'ts must be parallel in count and intensity.** A strong Do implies an equally strong Don't forbidding the opposite.

12. **Base unit is always 8px.** This is not brand-specific — it is a universal constraint of the format.

13. **Section 9 is the final section without exception.** The Agent Prompt Guide is always last, acting as a summary and usage guide.

---

*Derived from analysis of 58 DESIGN.md files spanning: airbnb, airtable, apple, binance, bmw, cal, claude, clay, clickhouse, cohere, coinbase, composio, cursor, elevenlabs, expo, ferrari, figma, framer, hashicorp, ibm, intercom, kraken, lamborghini, linear.app, lovable, meta, minimax, mintlify, miro, mistral.ai, mongodb, nike, notion, nvidia, ollama, opencode.ai, pinterest, posthog, raycast, renault, replicate, resend, revolut, runwayml, sanity, sentry, shopify, spacex, spotify, stripe, supabase, superhuman, tesla, together.ai, uber, vercel, voltagent, warp, webflow, wise, x.ai, zapier*
