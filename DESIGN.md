---
version: alpha
colors:
  primary: "#7aa2ff"
  primarySoft: "#212a3d"
  background: "#16181c"
  surface: "#1d2026"
  text: "#e9edf4"
  muted: "#9aa6b8"
  border: "#2e333c"
  focusRing: "#67e8f9"
  shelf: "#101216"
  highlight: "#22d3ee"
typography:
  display:
    fontFamily: "Segoe UI Variable Display, Segoe UI, system-ui, sans-serif"
  body:
    fontFamily: "Segoe UI Variable Text, Segoe UI, system-ui, sans-serif"
rounded:
  card: "16px"
  control: "11px"
spacing:
  unit: "4px"
components:
  card:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.card}"
---

## Overview
Multiapp is a personal launch shelf for Brazilian Portuguese speakers. Product register. Compact, easy to scan and practical on a phone. Signature: a charcoal rounded-square tile holding a gradient "m" that runs cyan → blue → violet → pink → coral, used as the app icon, favicon, installable manifest icon and the lockup mark; the same gradient returns on the wordmark and primary action. The canvas is a deep charcoal; the floating near-black navigation and the blue outline on selected destinations anchor the workspace. Compact product headings keep the apps in view. Library, site passwords and AI keys share the same hierarchy. Avoid marketing hero sections, large decorative cards flattened by pure black, neon washes behind body copy, and gradient type outside the wordmark and the login headline.

## Colors
The frontmatter documents the runtime palette in app/globals.css :root. CSS variables are the canonical runtime owner; all UI consumes these variables, without a second theme adapter. The canvas is charcoal `#16181c`, cards are `#1d2026`, the shelf is near-black `#101216` and borders are `#2e333c`. Text is `#e9edf4` (15.1:1 on the canvas), metadata `#9aa6b8` (7.2:1) and links/icons `#7aa2ff` (7.1:1). The brand gradient is the only saturated surface: `linear-gradient(115deg, #22d3ee, #3b82f6 32%, #6366f1 56%, #a855f7 78%, #ec4899)`, used on the mark, the wordmark and the primary button. The primary button uses deep ink `#071019`. The selected workspace uses a blue-tinted surface, a visible outline and a heavier label. Category dots borrow the same stops plus a coral and an emerald for variety, and their pills pair a light hue with a dark tint (8.4:1 or better). Error feedback uses `#f87171` on dark red surfaces. Focus uses `--focus-ring` (#67e8f9), 12.3:1 on the canvas, so the ring meets the 3:1 non-text minimum without relying on color alone. Gradient is an accent: no gradient body backgrounds, no gradient body text.

## Typography
Segoe UI Variable for display and body keeps Portuguese accents legible with system fallbacks. Library headings use `clamp(26px, 2.7vw, 38px)` and name the selected workspace. App names and supporting copy use 14px. Hostnames use 12px.

## Layout
Desktop navigation is 244px wide, inset 14px. The main shell starts at 272px and the content is capped at 1240px. The workspace title and Adicionar app action share one row. Search, sorting and view controls sit directly above the app shortcuts. The grid uses 192px minimum columns and 10px gaps. At 800px and below, Todos os apps and PMSC remain visible above the content while the other destinations stay in the existing drawer. At 560px and below search gets its own row. At 480px and below shortcuts become a single column with the hostname visible. List mode uses one column at every width.

## Elevation & Depth
Fine borders on near-flat charcoal surfaces with a subtle vertical gradient; cards gain a light border and a deeper shadow on pointer hover. The floating sidebar has one ambient shadow and a hairline border. Dialogs and menus sit on a stronger black shadow, and the overlay dims the page instead of blurring it. No decorative hero media: favicons are the useful images here.

## Shapes
10px tiles, 11px buttons and search fields, and 10px layout toggles. App favicons reserve a 32px square with a letter fallback. PMSC uses the same cyan token as the highlight for its category dot. Shared primitives own modal and menu behavior. The brand mark is a 30px charcoal tile in the lockup.

## Components
Canonical map is in UX-CONTRACT.md. Controls have visible focus, hover and pressed states. The focus ring is `--focus-ring` at 3px, meeting 3:1 against every surface it lands on. On touch layouts every control reaches a 44px minimum target without enlarging its icon, and pointer-only effects sit behind `@media (hover: none)` so a tap never leaves a hover state behind. Counters use tabular numbers so digit changes do not shift the layout. Sidebar tab copy is split into characters by GSAP for a short entrance and pointer wave, always with a full visually hidden copy for assistive technology. Global scrollbar tokens apply to all containers. Dialogs fit viewport and scroll inside. Empty and error states keep navigation usable. Toast actions remain until dismissed or superseded. Reduced motion disables transitions and GSAP effects.

## Do's and Don'ts
Keep add and open actions easy to find. Keep app controls visible for pointer, keyboard and touch users. Use the same card and editor across the library, favorites, categories and PMSC. Identify the editable starter apps in Todos os apps.

The library toolbar groups view controls beside the options menu, which holds Modo foco and Copiar lista em Markdown. Focus mode centers the collection at 1100px and keeps its exit action in the toolbar. Search shortcuts sit in an expandable native details element below the collection.

## Account gate
The first screen is the login. Two panels at 900px and wider: the near-black shelf with the gradient mark, the promise in two lines ("Todos os seus apps." in off-white / "Uma senha só." in the cyan-to-violet gradient), one supporting sentence, three short benefits and the "Menos abas. Mais foco." line; the charcoal panel with a `#1b1e24` card holding an underlined Entrar/Criar conta control, two labeled fields, a reveal-password button, one primary action and a text switch. Below 900px the shelf becomes a compact header (mark, eyebrow, headline) and the card follows; the benefits list is hidden rather than squeezed. Below 400px the card loses side padding, not the 44px targets. The account menu in the top bar repeats the username and holds "Importar e exportar", "Buscar mudanças de outro aparelho" and "Sair da conta". The sync status next to it names the truth: Sincronizado, Salvando… or Sem conexão — salvo neste aparelho.

