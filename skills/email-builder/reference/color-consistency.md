# Color consistency

Read this before planning colors or changing text, button or background colors. Keep the color
plan with the email's plan in the conversation. Field names and their semantics come from the
schema parts named below; how the editor applies colors comes from the editor behaviour in the
rules.

## Choose foreground/background pairs

For each section or scope you touch, choose its actual background together with the body,
heading, link and button text colors and the button fill, plus any intended dark-theme pairs.
Reuse coherent pairs from the reference or the Business Profile, keeping their roles together,
and choose legible combinations where the design is yours to choose. Keep unrelated local
exceptions and shared theme values.

Find the painted surface through the parent layers. Transparent shows the layer below; it does
not mean white. Keep these layers apart:

| Role | Where it lives (schema part) |
| --- | --- |
| Outer page | general background (`settings.general`) |
| Stripe gutters / centered body | stripe background outside the body and content background inside it (`stripe`) |
| Local panel | structure or container background (`structure`, `container`) |
| Text block | the text block (`text`) |
| Area text and links | text and link colors of the header, content, footer and info areas (`settings.stripes`) |
| Shared heading level | heading colors per level (`settings.headings`) |
| Button text and fill | the button block (`button`); shared defaults in `settings.buttons` |

Image-backed, gradient or unresolved surfaces need visual evidence; do not substitute a guessed
solid color to claim a contrast check passed. A theme color change does not mean every heading,
button or local exception has that color. Do not change a shared heading level to repair one
local exception. Links are a role of their own.

## Text colors

How to color a text block or a part of it is in the schema part `text` and the editor behaviour
of the rules; read them before changing text colors. Keep intentional multicolor text, never
recolor a whole block to fix one part of it, and a content-only edit keeps the text's colors.

Do not flatten the design to pass a check. Report a color treatment you could not keep instead of
inventing a workaround.

Check light and authored dark colors separately. Do not invent dark settings where the schema
has none, or promise that every email client leaves light colors unchanged.

## Check before the final screenshots

Read the affected elements with `get_document_element_state`, including the defaults the server
set on insert, and the parent and theme backgrounds that paint behind them.

- Compare equivalent color values, not their spellings.
- Check the chosen pairs, button fills and authored dark overrides. Calculate contrast for known
  opaque solid pairs; an unknown or image-backed surface is not a passing static check.
- Fix accidental contradictions with `update`. A successful write is not a color audit.

Check every element in the scope, but report only the counts checked, the conflicts and the
unresolved surfaces, not every passing pair. Never hide a failed or skipped check.

This check covers only the planned build or the edited elements. It adds reads, not screenshots:
the screenshots are the ones the mode already takes.
