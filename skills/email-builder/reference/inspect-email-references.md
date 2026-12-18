# Email, HTML and image references

Read this topic during INSPECT when the reference is a live email or template, HTML/CSS, an
image or screenshot, or a Figma export. The rest of INSPECT stays in
[Resolve and inspect](resolve-and-inspect.md).

## Acquire

Source PNGs are preferred evidence, not a prerequisite for continuing from an authorized
HTML/CSS reference. Try `get_screenshot` for a live Stripo email or template; a missing local browser
does not make remote MCP previews unavailable. For HTML/CSS without usable source previews,
try the host's documented renderer unless it is already known to be unavailable. If the
browser, renderer, or image-viewing capability is missing or unsupported, continue from the
source HTML/CSS and available native model. Do not repeat a known capability failure, install
a browser, or ask the user to provide PNGs solely to proceed. Retry a transient preview failure
once; never treat an authorization denial as permission to use another acquisition path.

For a live Stripo reference, read `get_screenshot` (`BOTH`, `includeImages=true`), `get_document_structure` and,
for the elements you reuse, `get_document_element_state`, together with the RESOLVE reads that do
not depend on them. Prefer this native model. If the reference has no model, use
`get_content(includeHtml=true)` or `export_to_html` and open the temporary HTML link they return. Read HTML together with embedded and separately supplied CSS; a separate CSS
file is not required when the provider returns self-contained HTML. Export JSON is an export
envelope, not proof of a native editor model. Inspect inline styles, media queries, image URLs and links, and reconstruct them as native
blocks. This fallback applies to all three regimes.
An authorization error is not a missing model; respect it. Retry a temporary acquisition failure
once before reporting it. Use only exports covered by the existing authorization.

## Examine

Look at the available screenshots. Use the native model for exact copy, links and asset
URLs. For an image or Figma reference, use its supplied or authorized exported
images. When source PNGs cannot be obtained or inspected and HTML/CSS is available, examine it:
content and section order, table/column structure, explicit widths and spacing, typography,
colors, backgrounds, assets, links, and responsive rules. Record the fallback and its cause in the plan; distinguish declared styles and inferred layout from observed rendering.
Continue building from that evidence without claiming a visual or pixel comparison. This
fallback applies to all three regimes, including Exact; it does not establish an exact visual
match. Source rendering or HTML inspection never verifies the saved target email.

## Saved modules

New emails copy editable content rather than saved-library bindings: a source module's blocks
are rebuilt as ordinary blocks with new ids. Report the copied content as detached; do not claim
saved-module identity or synchronization. If keeping a saved-library identity is an explicit
requirement, this creation path is unsupported; report it.

## Verify an Exact reproduction

During VERIFY, in addition to the screenshot checks of the saved email:

For **Exact**, when source PNGs are available, compare screenshot to screenshot against the original source
at matching viewport widths.
Check content order, section dimensions, colors, typography, spacing, image crops, alignment,
and mobile stacking. Correct visible differences in the same draft and repeat the comparison.
Use side-by-side views or an overlay; a pixel-diff score alone cannot establish fidelity.
If only one source viewport is available, compare that viewport and separately inspect the
other target layout, stating that its source comparison is unavailable. If perfect reproduction
is impossible, keep the closest editable result and report the specific differences and causes
(for example an unavailable font, asset, or unsupported layout). Do not claim an exact match
or silently change to Tailored or Creative.
When source PNGs are unavailable, compare the saved model and available target previews with
the inspected source HTML/CSS and report that source visual fidelity is unverified. Continue
the saved-target checks of the skill's VERIFY step; missing source PNGs do not require another user-supplied artifact.
