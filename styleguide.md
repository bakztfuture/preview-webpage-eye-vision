RetroOS

# Core identity

* **Vibe:** utilitarian, cramped, beveled. No shadows, no rounded corners, no motion.
* **Surface model:** everything is either **raised** (buttons) or **sunken** (inputs/panels).
* **Density:** low padding, small type, tight line height (1.2).
* **Color depth:** flat fills or strict 2-stop gradients only (title bars).

# Palette (authoritative)

* **Global bg:** `#C0C0C0` (desktop/surface)
* **Panel face:** `#DFDFDF` (control background)
* **Edge / shadow:** `#808080`
* **Highlight:** `#FFFFFF`
* **Text / outline:** `#000000`
* **Title bar (active):** top `#000080` → bottom `#1084D0` (vertical gradient)
* **Title bar (inactive):** top `#808080` → bottom `#B5B5B5` (optional if you add inactive windows)
* **Accent blocks (icons, pixel sprites):** low-saturation solids (teal `#008080`, etc.) — no modern gradients.

# Typography

* **Font stack:** `"Tahoma","MS Sans Serif",sans-serif`
* **Size:** `10px` base
* **Line height:** `1.2`
* **Smoothing:** `-webkit-font-smoothing: none; -moz-osx-font-smoothing: grayscale;`
* **All-caps:** only in **title bars**. Never elsewhere.

# Window chrome

* **Outer frame:** 2px border `#808080` with **inner inset** (simulate plastic bezel): `box-shadow: inset 0 0 0 2px #FFFFFF`.
* **Title bar:** 24px height; left 16×16 app icon; centered/left title in white, bold, all-caps.
* **System buttons:** text buttons are fine; if you draw glyphs, keep them 1-bit looking.

# Menus (File / Edit / View / Help)

* **Bar background:** `#DFDFDF` with **raised** border (top/left `#FFFFFF`, right/bottom `#808080`).
* **Items:** plain text; no hover fade. If you implement dropdowns later, they’re **raised** lists with hard separators.

# Panels & grouping

* **Sunken panels (`.panel98`):** top/left `#808080`, right/bottom `#FFFFFF` (this reverses the light to look inset).
* **Spacing between panels:** **2px max**.
* **No shadows.** No rounded corners. Ever.

# Buttons

* **Raised default:**

  * `border-top/left: 2px #FFFFFF`
  * `border-right/bottom: 2px #808080`
* **Active/pressed:** **invert** the border colors to look sunken.
* **Focus:** 1px **black** outline (`outline-offset: -3px`).
* **Padding:** ~`3px 8px`. Keep them small.
* **Cursor:** default arrow (no pointer hand) unless it’s obviously a link.

# Inputs (text, select, textarea)

* **Sunken field:**

  * `border-top/left: 2px #808080`
  * `border-right/bottom: 2px #FFFFFF`
* **Textarea:** add inner inset (`box-shadow: inset 1px 1px #FFFFFF, inset -1px -1px #808080`).
* **Font in textareas:** monospaced is era-accurate for large text blocks.

# Checkboxes & radios

* **Checkbox:** 13×13 px, `#C0C0C0` face, 1px black outline, inner highlights (`inset 1px 1px #FFF`, `inset -1px -1px #808080`).
* **Checked mark:** chunky solid fill or sprite; keep it **pixel** harsh.
* **Radio:** same bevel as checkbox; filled dot on check (no gradients).

# Slider (if used)

* **Track:** `#B0B0B0` with 1px black border + inset highlights.
* **Thumb:** **square** 10×10, `#C0C0C0`, 1px black border, inset highlights. No rounds.

# Iconography

* **Resolution:** 16×16 (and 32×32 for larger spots), **pixelated** with `image-rendering: pixelated`.
* **Format:** `.ico` or low-res PNG.
* **Style:** dithering OK, but no semi-transparent blurs.
* **Placement:** always left of label in toolbars; a single 16×16 in title bar.

# Scrolling & cursor

* **Scrollbars (WebKit):** track `#C0C0C0`, thumb `#B0B0B0` with black border & inset highlight.
* **Cursors:** classic arrow / I-beam; do not swap to modern pointer hand for buttons.

# Motion & feedback

* **Transitions/animations:** **off**. Any hover states = immediate border or bg flip.
* **Pressed feedback:** border inversion only (no scale, no opacity fades).

# Spacing & rhythm

* **Gaps:** 2px micro-gaps between controls.
* **Internal padding:** 2–4px.
* **Overall:** slightly cramped. Favor dense lists over airy cards.
* **Alignment:** accept tiny 1–2px misalignments. It’s era-authentic.

# Shadows & radii (for the millionth time)

* **Drop shadows:** none on surfaces.
* **Border radius:** 0 everywhere.

# Accessibility guardrails (within constraints)

* **Focus ring:** always visible (1px black).
* **Contrast:** black text on `#DFDFDF` face is fine; avoid mid-gray text.
* **Hit targets:** 26–32px button height is modern best practice, but if you keep it short, compensate with spacing and big click areas around text.

---

## Implementation tokens (copy/paste)

Use these CSS variables (already match your app):

```css
.win98 {
  --bg: #C0C0C0;
  --face: #DFDFDF;
  --edge: #808080;
  --hi: #FFFFFF;
  --black: #000000;
  --titleTop: #000080;
  --titleBot: #1084D0;
}
```

### Raised vs Sunken primitives

```css
/* Raised (buttons, menu bar) */
.raised {
  border-top: 2px solid var(--hi);
  border-left: 2px solid var(--hi);
  border-right: 2px solid var(--edge);
  border-bottom: 2px solid var(--edge);
}

/* Sunken (panels, inputs) */
.sunken {
  border-top: 2px solid var(--edge);
  border-left: 2px solid var(--edge);
  border-right: 2px solid var(--hi);
  border-bottom: 2px solid var(--hi);
}
```

### Title bar, window frame

```css
.window98 { border:2px solid var(--edge); box-shadow: inset 0 0 0 2px var(--hi); }
.titlebar {
  height:24px; display:flex; align-items:center; gap:6px; padding:0 6px;
  color:#fff; font-weight:700; text-transform:uppercase; letter-spacing:.3px;
  background: linear-gradient(to bottom, var(--titleTop), var(--titleBot));
}
```

### Kill modernisms

```css
.win98, .win98 * { transition:none !important; animation:none !important; }
.win98 .shadow, .win98 .shadow-sm, .win98 .shadow-md { box-shadow:none !important; }
.win98 [class*="rounded"] { border-radius:0 !important; }
```

---

## Component rules (map to your code)

* **Panels:** use `.panel98` for all content zones (right now you already do).
* **Buttons:** default to raised; add `:active` to invert borders; add `:focus { outline:1px solid #000; outline-offset:-3px }`.
* **Inputs/Textareas:** sunken with white fill; textareas get extra `box-shadow: inset 1px 1px var(--hi), inset -1px -1px var(--edge)`.
* **Pills/Tags:** style as small **square** micro-buttons, not rounded chips.
* **Filter bars:** keep everything on a single line, 2px gaps, no flex centering.
* **Status bar:** a single sunken strip at bottom reading `Ready`.

---

## Do & Don’t (quick checks)

**Do**

* Tahoma 10px everywhere; line-height 1.2.
* 2px borders for depth; invert on press.
* Two-stop gradient only for title bars.
* Use 16×16 pixel icons with `image-rendering: pixelated`.

**Don’t**

* No drop shadows, rounded corners, or blur/glow.
* No transitions, fades, or easing.
* No card metaphors or big airy white space.
* No modern pointer hand on buttons.

---

## Optional authenticity add-ons

* **Inactive window state:** gray title bar, muted controls.
* **Alt-menu shortcuts:** underline letters (access keys).
* **Win98 scrollbars for non-WebKit:** faux tracks with nested divs.
* **Sound cues:** (if you must) classic click/beep wavs on focus and errors.

---

### TL;DR checklist to pass “Win98 sniff test”

* [ ] Global bg `#C0C0C0`, panels `#DFDFDF`
* [ ] Title bar `#000080 → #1084D0`, all-caps white text
* [ ] Tahoma 10px, dense line height
* [ ] Zero radius, zero shadows, zero transitions
* [ ] 2px raised vs sunken borders everywhere
* [ ] Buttons invert border on press; inputs are sunken
* [ ] 2px gaps; slightly cramped layout
* [ ] Pixelated 16×16 icons, no anti-aliased fluff

If you want, I can turn this into a **lintable CSS “conformance sheet”** that auto-flags any modernisms (rounded corners, box-shadows, transitions) in your DOM and suggests the fix.
