<!-- SEED: re-run /impeccable document once there's code to capture the actual tokens and components. -->

---
name: Academic Casual Staffing Marketplace
description: A compliance-first marketplace connecting verified casual academics to Australian university course convenors.
colors:
  primary: "oklch(0.42 0.14 250)"
  primary-hover: "oklch(0.35 0.12 250)"
  accent: "oklch(0.60 0.12 45)"
  accent-hover: "oklch(0.52 0.11 45)"
  bg: "oklch(1.00 0.00 0)"
  surface: "oklch(0.97 0.005 250)"
  ink: "oklch(0.18 0.02 250)"
  ink-muted: "oklch(0.55 0.03 250)"
  success: "oklch(0.55 0.12 145)"
  warning: "oklch(0.65 0.11 85)"
  danger: "oklch(0.55 0.14 25)"
  border: "oklch(0.88 0.01 250)"
typography:
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "clamp(2rem, 5vw, 3.5rem)"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "clamp(1.5rem, 3vw, 2.25rem)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "normal"
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "normal"
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0.01em"
rounded:
  sm: "4px"
  md: "8px"
  lg: "12px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
  3xl: "64px"
---

# Design System: Academic Casual Staffing Marketplace

## 1. Overview

**Creative North Star: "The Common Room"**

A shared space where colleagues gather to help one another out — warm, institutional but informal, trustworthy without being bureaucratic. The visual system draws from the calm density of a well-organised library reading room: clear hierarchy, generous whitespace, and nothing that shouts for attention. Every surface prioritises readability and task completion over decoration.

This system rejects the three traps identified in the product strategy: the SaaS-cream monoculture (warm beige backgrounds with geometric illustrations), the corporate HR software aesthetic (dense data tables and joyless forms), and the gig-economy flash of Uber or Airtasker (neon accents, hustle language, dark patterns). Instead, it channels the restrained confidence of institutional design — like a modern university library or a well-edited academic journal — made approachable through warm accents and human-scale typography.

The mood is **calm, competent, and collegial**. Users are highly educated, time-poor, and often stressed. The interface should feel like a colleague who has their act together: organised, clear, and quietly helpful.

**Key Characteristics:**
- Pure white backgrounds with cool-tinted surfaces — no cream, no warmth-by-default
- Single warm humanist sans-serif family (Inter) at all weights — authoritative at 600, approachable at 400
- Deep cobalt primary (`oklch(0.42 0.14 250)`) carries structural weight; warm terracotta accent (`oklch(0.60 0.12 45)`) appears sparingly for urgent actions and human warmth
- Flat-by-default elevation; shadows appear only as response to state (hover, focus, elevation)
- Restrained motion: state changes and feedback transitions, no choreographed entrances
- Information-dense layouts that respect scanability — linear-style calm density, not spreadsheet chaos

## 2. Colors

The palette is built around a deep cobalt anchor with a warm terracotta counterpoint. The strategy is **Committed**: one saturated color (cobalt) carries 30–40% of the surface through navigation, headers, and primary actions. The accent (terracotta) is used on ≤10% of any screen — its rarity is the point.

### Primary
- **Deep Cobalt** (`oklch(0.42 0.14 250)`): Navigation bars, primary buttons, active states, section headers. The institutional authority colour. Used wherever the platform needs to signal "this is official, this is trustworthy."
- **Cobalt Deep** (`oklch(0.35 0.12 250)`): Hover and pressed states for primary elements. Darker but same hue family.

### Accent
- **Warm Terracotta** (`oklch(0.60 0.12 45)`): Urgent fill badges, critical CTAs ("Post Need Now"), human-centred moments. The warmth in the system. Used sparingly — when it appears, it means "a person needs attention."
- **Terracotta Deep** (`oklch(0.52 0.11 45)`): Hover state for accent elements.

### Neutral
- **Pure White** (`oklch(1.00 0.00 0)`): Page backgrounds. Literal `#ffffff`. No hidden warmth, no cream tint.
- **Cool Paper** (`oklch(0.97 0.005 250)`): Cards, panels, table row alternates. A barely-there cool tint that separates surfaces without adding visual weight.
- **Charcoal Ink** (`oklch(0.18 0.02 250)`): Body text, headings. Deep charcoal with a hint of blue — warmer than pure black, cooler than warm grey. WCAG 7:1 against white.
- **Muted Ink** (`oklch(0.55 0.03 250)`): Secondary text, captions, timestamps, placeholder content. 3.5:1 against white.
- **Cool Border** (`oklch(0.88 0.01 250)`): Dividers, input borders, card outlines. Subtle and cool.

### Semantic
- **Verified Green** (`oklch(0.55 0.12 145)`): Credential attestation badges, compliance checks, success states. Not neon — institutional and calm.
- **Urgent Amber** (`oklch(0.65 0.11 85)`): "< 48 hours" flags, warnings that need attention but aren't errors.
- **Compliance Red** (`oklch(0.55 0.14 25)`): Errors, non-compliance alerts, missing credentials. Serious but not alarming.

### Named Rules
**The One Voice Rule.** The primary accent (terracotta) is used on ≤10% of any given screen. Its rarity is the point. If a screen feels warm, there is too much terracotta.

**The White Background Rule.** Page backgrounds are `oklch(1.00 0.00 0)` — pure white. Not 0.99, not chroma 0.002. The warmth lives in the brand colours and typography, not in the surface.

## 3. Typography

**Display & Body Font:** Inter (with -apple-system, BlinkMacSystemFont system fallback)

**Character:** A single warm humanist sans-serif that feels authoritative at weight 600 and approachable at weight 400. Inter's open apertures and moderate x-height make it highly legible at small sizes (credential metadata, pay rates) while its weight range provides strong hierarchy without needing a second family. No serifs, no mono — one voice, many weights.

### Hierarchy
- **Display** (600, `clamp(2rem, 5vw, 3.5rem)`, line-height 1.1, letter-spacing -0.02em): Hero headlines on landing pages, empty states, major confirmations. Used sparingly — max once per screen.
- **Headline** (600, `clamp(1.5rem, 3vw, 2.25rem)`, line-height 1.2, letter-spacing -0.01em): Page titles, section headers, modal titles. The workhorse heading size.
- **Title** (600, 1.25rem, line-height 1.3): Card titles, list item headings, profile names. The most common heading size.
- **Body** (400, 1rem/16px, line-height 1.6): All body copy, descriptions, form labels. Max line length 65–75ch. `text-wrap: pretty` on long prose.
- **Label** (500, 0.875rem, line-height 1.4, letter-spacing 0.01em): Buttons, badges, form field labels, navigation items. Slightly tighter and weightier than body for scanability.

### Named Rules
**The Single Family Rule.** Inter at every scale. No serif pairing, no mono for code blocks, no second display font. Weight contrast (400 vs 600) provides all the hierarchy needed.

**The Readable Length Rule.** Body copy never exceeds 75ch. If a paragraph container is wider, the text block inside it is constrained. Academics read dense text; we respect their eyes.

## 4. Elevation

Flat by default. The system uses tonal layering (white bg → cool paper surface) to create depth, not shadows. Shadows appear only as a response to state: hover elevation, focused inputs, dropdown menus, modals.

### Shadow Vocabulary
- **Ambient Hover** (`0 2px 8px oklch(0.18 0.02 250 / 0.08)`): Cards and interactive surfaces on hover. Subtle lift, not a dramatic float.
- **Focused Input** (`0 0 0 3px oklch(0.42 0.14 250 / 0.15)`): Focus rings using primary colour at low opacity. No blur, no glow — a clean halo.
- **Dropdown / Popover** (`0 4px 16px oklch(0.18 0.02 250 / 0.12)`): Floating menus, date pickers, credential detail panels. Slightly more presence than hover.
- **Modal** (`0 8px 32px oklch(0.18 0.02 250 / 0.16)`): Dialog overlays, contract preview modals. The heaviest shadow in the system.

### Named Rules
**The Flat-By-Default Rule.** Surfaces are flat at rest. If a card has a shadow when not hovered, focused, or elevated, the shadow is too heavy.

## 5. Components

*No components exist yet. This section will populate during implementation and a subsequent `/impeccable document` scan.*

*Planned component inventory (for future extraction):*
- **Primary Button**: Deep cobalt fill, white text, 8px radius, 16px 24px padding. Hover: cobalt deep + ambient hover shadow. Focus: focused input ring.
- **Accent Button**: Terracotta fill, white text. Reserved for urgent actions ("Post Need — Urgent", "Apply Now"). Same shape as primary, different emotional register.
- **Ghost Button**: Transparent bg, cobalt text, 1px cool border. Secondary actions, filter toggles.
- **Credential Badge**: Verified green dot + label. Compact, status-oriented.
- **Urgent Flag**: Terracotta pill, white text, "< 48 hrs" label.
- **Rate Card**: Surface background, clean border, pay rate prominently displayed with award/EA reference.
- **Academic Profile Card**: Avatar + name + credential attestation badges + subject tags.
- **Need Card**: Role type + subject + dates + urgency flag + matched count.
- **Input Field**: White bg, cool border, focused input ring. No floating labels — clear static labels above.
- **Navigation**: Deep cobalt bar, white text, minimal items. Persistent on product surfaces.

## 6. Do's and Don'ts

### Do:
- **Do** use pure white (`oklch(1.00 0.00 0)`) for page backgrounds. The warmth lives in the brand colours, not the surface.
- **Do** cap body text at 75ch maximum line length. Respect the reader.
- **Do** use weight contrast (400 vs 600) for hierarchy within the single Inter family.
- **Do** use terracotta sparingly — ≤10% of any screen. Its rarity signals urgency and human warmth.
- **Do** use `text-wrap: balance` on h1–h3 and `text-wrap: pretty` on long prose.
- **Do** respect `prefers-reduced-motion` — state transitions become instant, no choreography.
- **Do** make interactive elements clearly distinguishable from static content through colour, weight, or cursor change.
- **Do** use focused input rings (`0 0 0 3px primary/0.15`) for all focusable elements — no disappearing outlines.

### Don't:
- **Don't** use SaaS-cream backgrounds. No warm beige, no sand, no parchment, no biscuit. Pure white only.
- **Don't** use corporate HR software patterns. No dense data tables as default views, no spreadsheet-grid layouts, no form-heavy wizard flows.
- **Don't** use gig-economy visual language. No neon accents, no "earn on your own terms" hustle copy, no Uber/Airtasker brightness or dark-mode dashboards.
- **Don't** use border-left or border-right greater than 1px as coloured accent stripes on cards, lists, or callouts. Use full borders, background tints, or nothing.
- **Don't** use gradient text (`background-clip: text`). Use a single solid colour for all text.
- **Don't** use glassmorphism (blur/backdrop-filter) as a default treatment. Flat and clear.
- **Don't** use tiny uppercase tracked eyebrow text above every section. One deliberate kicker is voice; an eyebrow on every section is AI grammar.
- **Don't** use numbered section markers (01 / 02 / 03) as default scaffolding unless the content is genuinely sequential.
- **Don't** use dark text on saturated mid-tone fills (primary buttons, accent badges). White text on saturated backgrounds reads cleaner due to the Helmholtz-Kohlrausch effect.
- **Don't** use arbitrary z-index values like 999 or 9999. Build a semantic scale: dropdown → sticky → modal-backdrop → modal → toast.
