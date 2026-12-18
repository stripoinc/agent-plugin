# Reconstructing reference geometry

For an Exact image/HTML reconstruction, read this before writing the plan and use it again on
the saved screenshots. Record the measurements and unresolved limitations in the plan. Measure
the supplied source, not a resized thumbnail. Work from this request's reference only; an earlier
result is not the original unless the user says it is.

## Measure before building

- Record each source image's pixel size and the reference's body width. For HTML, read explicit
  widths, padding, backgrounds, media queries and vertical alignment; without source images,
  record this layout as inferred from code, not measured. For screenshots, measure the body edges
  and the section boundaries.
- List each logical row in reading order with its desktop columns and mobile order. A repeated
  item keeps its image, title, description and button together: one structure per repeated row,
  not one column of all titles next to one column of all descriptions. One image holding several
  unrelated rows loses their editable alignment and mobile order; use the individual visuals.
- Record the outer page, the stripe outside the body, the body fill and inner panel fills
  separately. Record content insets at their actual parent, column widths, gutters, vertical
  alignment, image bounds, corner radius and button width mode at both breakpoints.
- Inventory the whole artwork, including bottom edges, rounded corners, shadows, ornamental strips
  and whitespace that sets alignment. Inspect tall screenshots in short sections rather than
  estimating from a thumbnail of the whole email.
- Give every hosted image its own descriptive name. After hosting, compare the saved image's
  bounds and composition on the screenshot with the source.

## Map measurements to the model

Do not rely on insert defaults or on the target's existing settings: its button borders, heading
alignment and other defaults must not leak into a reconstruction. Set the general settings from
the source explicitly. Look up an unfamiliar field in its schema part and use the smallest
representation that keeps the visible relationship.

| Reference relationship | Native representation |
| --- | --- |
| Outer page versus centered body band | The general background, the stripe background (outside the body) and the stripe content background (inside) are separate. Do not paint the body band color outside unless the source bleeds across the viewport. |
| Text on a photo or colored panel | Put the photo on the structure or container background and keep child text backgrounds transparent. Keep its measured content width, position and height (through content and padding). A separate image followed by text is a different layout. Clear stale background images when replacing a layer. |
| Edge-to-edge image next to inset copy | Keep the structure's padding at zero and put the inset on the text container; set the container's vertical alignment from the source. A structure inset shrinks both columns. |
| Repeated paired items | One structure per pair, with the paired blocks in its columns. Check the mobile reading order and invert the containers only where the source requires it. |
| Product images on a shared baseline | Keep each image's source canvas and whitespace, or map its individual offset. Images of different heights aligned to the top do not keep the source baseline. |
| Circular or rounded image | Use the image's native radius; keep baked corners and the complete silhouette. |
| Fixed versus fluid image | Set the desktop and mobile sizes and mobile responsiveness deliberately. A stacked column already gets the mobile body width: do not shrink the image a second time. |
| Content-width button | Set fit-to-container explicitly for both breakpoints. A short source button must not stretch to the full mobile width. If source buttons share a visual width but their labels differ, size each one's horizontal padding and check the saved width. |
| Heading alignment | Check both the block alignment and the shared heading level's mobile alignment, which can override the block on mobile. |
| Short divider | A fixed pixel line width with explicit alignment; `100%` means the full container. |
| Social row above legal copy | A separate row at the measured width, not squeezed into the legal-text column. |

Sum insets through stripe, structure, container and block; adding the same gutter twice is a
layout error. Never turn native text or controls into an image to match a screenshot. For
background placement and sizing, follow the editor behaviour in the rules, then check the saved
photo crop and text contrast against the source.

**Mobile pitfalls.**

- A desktop two-column image/quote row with mobile responsiveness off keeps the text in a narrow
  column on mobile. Turn stacking on and set inversion deliberately so each image stays with its
  own quote. Check text contrast on the actual saved panel ([Color consistency](color-consistency.md)).
- When a row of cards or counters stacks on mobile, set each container's mobile vertical padding
  from the source mobile design. Desktop top/bottom padding repeated on every stacked column
  multiplies the section's height. Count each text block's vertical padding too: an 18px bottom
  inset on every heading adds 72px to a four-column counter row after stacking, even when the
  heading's HTML margin is zero. Compare the saved section height with the source mobile image.
- Keep the outer stripe color apart from the centered content color when the source shows gutters
  around a tinted panel.
- Make horizontal separators with a native border, never with repeated `━`/`─` characters: they
  form one unbreakable run and can widen the whole mobile email.
- The rules' editor behaviour describes how mobile font sizes and column widths are overridden.
  Check compact dividers and label/value rows on the saved mobile screenshot, not only in the
  element state.
- Menu stacking on mobile is not an interactive hamburger menu. A static hamburger glyph with
  hidden links is no substitute: report the unsupported behaviour and the visible difference.
- Decorative social icons without supplied destinations: use the native social block and say that
  its links are unverified.

## Verify the saved email by region

Use the structure and screenshots read after the same write. Compare at the same width without
stretching either image to the other's height. If you can render the source HTML in your
environment, render it at the screenshot's width; otherwise compare the saved model and
screenshots with the HTML/CSS and mark the source comparison unverified. With only a desktop
source, review mobile for defects but do not claim it matches an unseen source.

With source images, compare section by section: the hero, each repeated-row pattern, colored
bands, buttons and the footer. Check row and column order, insets, image edges, backgrounds,
alignment, overlays, element sizes and mobile stacking, including the lower half of long emails.
Counts of texts or images and a successful save do not prove layout fidelity. A substituted font
can be disclosed on its own; it does not excuse a different topology, a clipped image, a missing
label or a misplaced button.

Keep a short review per region: source measurement, saved measurement, pass/defect/unverified and
the cause. Fix every repairable defect in the same draft and look at fresh desktop and mobile
screenshots. Report the saving and the visual fidelity separately; if a defect remains, say
`saved, visual defects unresolved` and name it. Call something a model limitation only with a
concrete missing field or a refused minimal change to show for it, not after one failed attempt.
