# Design System Inspired by {BrandName}

## 1. Visual Theme & Atmosphere

{2–3 paragraphs of atmospheric prose. Paragraph 1: overall visual impression, background, accent color, emotional tone. Paragraph 2: typography signature — font, weight, size, tracking. Paragraph 3: what makes this design unmistakably this brand.}

**Key Characteristics:**
- {Accent color + hex} — {brief descriptor}
- {Background treatment} — {brief descriptor}
- {Font} at {size/weight} — {descriptor}
- {Distinctive interaction or animation pattern}
- {Border radius philosophy}
- {Elevation / shadow approach}
- {Core design philosophy statement}

## 2. Color Palette & Roles

### Primary
- **{Brand Color Name}** (`#{hex}`): {role — primary CTA, brand anchor, etc.}
- **{Background Name}** (`#{hex}`): {role — page canvas, primary surface}
- **{Text Color Name}** (`#{hex}`): {role — primary text, headings}

### Secondary & Accent
- **{Accent Name}** (`#{hex}`): {role}
- **{Hover/Active Name}** (`#{hex}`): {role — hover state for primary}

### Surface & Background
- **{Surface Name}** (`#{hex}`): {role — card backgrounds, elevated surfaces}
- **{Border Name}** (`rgba(...)`): {role — card borders, dividers}

### Neutrals & Text
- **{Primary Text}** (`#{hex}`): {role — headings, emphasis}
- **{Secondary Text}** (`#{hex}`): {role — body, descriptions}
- **{Muted Text}** (`#{hex}`): {role — captions, placeholders}

### Semantic
- **{Success Color}** (`#{hex}`): {role — success states, positive indicators}
- **{Error Color}** (`#{hex}`): {role — error states, destructive actions}
- **{Warning Color}** (`#{hex}`): {role — warnings, caution}

## 3. Typography Rules

### Font Family
- **Display / Heading**: `{FontName}`, fallback: `{system-fallback}`
- **Body / UI**: `{FontName}`, fallbacks: `{Helvetica, Arial, sans-serif}`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|------|------|------|--------|-------------|----------------|-------|
| Display Hero | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Section Heading | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Sub-heading | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Card Title | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Body | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Button | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Caption | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |
| Small | {Font} | {N}px ({rem}rem) | {weight} | {lh} | {ls} | {notes} |

### Principles
- **{Label}**: {typographic principle — e.g., "Weight as voice: weight 300 signals confidence without aggression"}
- **{Label}**: {typographic principle}
- **{Label}**: {typographic principle}
- **{Label}**: {typographic principle}

## 4. Component Stylings

### Buttons

**Primary {Adjective}**
- Background: `#{hex}`
- Text: `#{hex}`
- Padding: {top-bottom}px {left-right}px
- Radius: {N}px
- Font: {size} {FontName} weight {weight}
- Hover: {description}
- Use: {Primary CTA context}

**Secondary {Adjective}**
- Background: {transparent or `#{hex}`}
- Text: `#{hex}`
- Padding: {top-bottom}px {left-right}px
- Radius: {N}px
- Border: {1px solid `#{hex}`}
- Hover: {description}
- Use: {Secondary action context}

**Ghost / Outlined**
- Background: transparent
- Text: `#{hex}`
- Border: `1px solid {rgba or hex}`
- Radius: {N}px
- Hover: {description}
- Use: {Tertiary action context}

### Cards & Containers
- Background: `#{hex}`
- Border: `1px solid {rgba or hex}`
- Radius: {N}px
- Shadow: `{box-shadow value}`
- Hover: {description}

### Navigation
- Background: {description}
- Links: {FontName} {size}px weight {weight}, `#{hex}` text
- Hover: {description}
- CTA: {button style} right-aligned
- Mobile: hamburger toggle at {breakpoint}

### Inputs & Forms
- Background: `#{hex}` or transparent
- Border: `1px solid #{hex}`
- Radius: {N}px
- Focus: {border or ring description}
- Text: `#{hex}`
- Placeholder: `#{hex}`
- Label: `#{hex}`, {size}px {FontName}

### Image Treatment
- {How images/photos are styled — border-radius, shadow, aspect ratio, treatment}
- {Any distinctive image pattern — full-bleed, masked, contained}

## 5. Layout Principles

### Spacing System
- Base unit: 8px
- Scale: {list actual values used, e.g., 4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, 96px}

### Grid & Container
- Max content width: {N}px
- {Column pattern at desktop}
- {Gutter/container padding}
- {Key layout patterns — full-bleed, centered, asymmetric}

### Whitespace Philosophy
- {Bullet or prose describing spatial philosophy — generous, dense, purposeful, dramatic, etc.}
- {How whitespace communicates brand values}

### Border Radius Scale
- Sharp ({N}px): {contexts}
- Standard ({N}px): {contexts — buttons, inputs, etc.}
- Card ({N}px): {contexts}
- Large ({N}px): {contexts}
- {Pill (9999px): buttons, tags — if applicable}

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| Flat (Level 0) | No shadow | Page background, inline elements |
| Surface (Level 1) | `{shadow value}` | Cards, panels |
| Raised (Level 2) | `{shadow value}` | Dropdowns, popovers |
| Overlay (Level 3) | `{shadow value}` | Modals, dialogs |
| Focus (Accessibility) | `{ring/outline value}` | Keyboard focus states |

**Shadow Philosophy**: {2–3 sentences on the brand's elevation approach — what type of shadows (colored, neutral, multi-layer, none), the philosophical rationale, and what the shadows communicate about the brand.}

## 7. Do's and Don'ts

### Do
- {Prescriptive rule — "Use X for Y"}
- {Prescriptive rule}
- {Prescriptive rule}
- {Prescriptive rule}
- {Prescriptive rule}
- {Prescriptive rule}
- {Prescriptive rule}
- {Prescriptive rule}

### Don't
- {Prohibitive rule — "Don't use X" / "Never apply Y"}
- {Prohibitive rule}
- {Prohibitive rule}
- {Prohibitive rule}
- {Prohibitive rule}
- {Prohibitive rule}
- {Prohibitive rule}
- {Prohibitive rule}

## 8. Responsive Behavior

### Breakpoints
| Name | Width | Key Changes |
|------|-------|-------------|
| Mobile | <{N}px | {Single column, nav collapses, hero text scales down} |
| Tablet | {N}–{N}px | {2-column layouts, partial nav} |
| Desktop | {N}–{N}px | {Full layout} |
| Large | >{N}px | {Expanded spacing, max-width centered} |

### Touch Targets
- Minimum tap target: 44px height
- {Button padding at mobile}
- {Nav link spacing at mobile}

### Collapsing Strategy
- {Hero type}: {Npx at desktop} → {Npx at mobile}
- Navigation: {horizontal links} → {hamburger at mobile}
- {Feature grid}: {N-column} → {single column}
- {Any other notable collapse behavior}

### Image Behavior
- {How images scale/crop across breakpoints}
- {Any breakpoint-specific image behavior}

## 9. Agent Prompt Guide

### Quick Color Reference
- Background: {Descriptor} (`#{hex}`)
- Text Primary: {Descriptor} (`#{hex}`)
- Text Secondary: {Descriptor} (`#{hex}`)
- Accent / CTA: {Brand Color Name} (`#{hex}`)
- Button Text: {Descriptor} (`#{hex}`)
- Border: {Descriptor} (`{rgba or hex}`)
- Secondary: {Descriptor} (`#{hex}`)

### Example Component Prompts
- "Create a hero section: {specific technical instructions — background color, font name, size, weight, line-height, letter-spacing, CTA button specs including bg, text, radius, padding, hover behavior}"
- "Design a card: {background, border, radius, shadow, title typography specs, body typography specs}"
- "Build navigation: {background, link font/size/weight/color, hover behavior, CTA button style}"
- "Create a form: {input background, border, radius, focus state, label specs, placeholder color}"

### Iteration Guide
1. {Most important brand rule — the single thing that makes it unmistakably this brand}
2. {Second most important — usually a color or typography rule}
3. {Third — often the elevation/shadow approach}
4. {Fourth — interaction/hover behavior}
5. {Fifth — what to avoid that would break the aesthetic}
6. {Sixth — spacing or radius rule}
7. {Seventh — any OpenType or typographic fine-tuning}
