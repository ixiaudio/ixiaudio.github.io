# Original-style frameless website

The main site pages preserve the original fixed desktop layout, menu graphics and content, replacing frames with HTML and CSS grid. The mobile layout adapts the main site, not the fixed stages of the classic apps.

The production `master` branch includes the latest classic web ports and Junk pages, their GPL notices, the original favicon, compact menu spacing, historical link notices and restored metadata. Original download files remain unchanged. The former frame-based site is preserved in `archive-frames-2026-12-29`, and ongoing maintenance takes place on `master` only.

The historical app ports are reconstructions: original resources, behavior, and full audio and MIDI/OSC operation may differ. Historical links may remain unavailable. A few separately maintained historical project pages still use their original framesets and have been retained as archive material. Syntax and internal references were checked; full interactive fidelity and behavior on physical mobile devices require further testing.

## Mobile layout

At widths below 765 CSS pixels, `content/modern.css` switches to a stacked layout with the original logo and palette, readable touch-sized navigation, wrapping section links, a fluid content column, and responsive legacy tables, images and contact form. The 765 × 410 desktop layout is unchanged. The classic web apps retain their own original fixed stages.

For visual review on a desktop browser, open `tools/responsive-preview.html` after starting the local HTTP server. The test-only preview embeds a representative main site page at selectable viewport widths and reports horizontal page overflow. The main site itself does not use this iframe.
