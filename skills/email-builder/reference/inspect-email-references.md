# Email, HTML and image references

Read this during INSPECT when the reference is a live email or template, HTML/CSS, an image or
screenshot, or a Figma export. The rest of INSPECT is in [Resolve and inspect](resolve-and-inspect.md).

## Read the reference

**A live Stripo email or template.** Read `get_screenshot` (`BOTH`) and `get_document_structure`,
together with the RESOLVE reads, then `get_document_element_state` for the elements whose exact
copy, links, colors or asset URLs you reuse. This native model is the best evidence.

**Without a native model** (an email from another provider, or a Stripo item the structure tools
cannot read), use its HTML: for a Stripo item, `get_content(includeHtml=true)` and open the
temporary `htmlUrl` it returns. Read the HTML with its embedded and separately supplied CSS:
inline styles, media queries, image URLs and links. Rebuild what you find as native blocks; never
carry scripts or raw HTML blocks into the email.

**An image, screenshot or Figma export.** Use the supplied or exported images; infer only what is
visible.

Look at every source image you have. When the source cannot be seen as an image, work from its
HTML/CSS and note in the plan that the layout is inferred from code, not observed. Do not install
software or ask the user for PNGs only to continue. Retry a temporary failure once; an
authorization error is final and is not a reason to try another way in.

## Examine

From the screenshots and the model or HTML, record what the plan needs: content and section
order, rows and columns, explicit widths and spacing, typography, colors and backgrounds, assets,
links and the mobile behaviour. Use the native model or the HTML for exact copy, links and asset
URLs, not the picture.

## Compare an Exact reproduction

During VERIFY, in addition to the checks of the saved email:

- **Source images available**: compare the source and the saved screenshots side by side at the
  same width (`get_screenshot` renders desktop in a 1440 px window and mobile at 390 px). Check
  content order, section sizes, colors, typography, spacing, image crops, alignment and mobile
  stacking; fix visible differences in the same draft and compare again. A pixel-difference score
  alone does not prove fidelity.
- **Only one source viewport**: compare that one; check the other layout for defects only and say
  that it has no source to compare with.
- **No source images**: compare the saved model and screenshots with the HTML/CSS and report that
  visual fidelity to the source is unverified.

If an exact reproduction is impossible, keep the closest editable result and report each
difference with its cause (an unavailable font, asset or unsupported layout). Do not claim an
exact match or silently change to Tailored or Creative. Inspecting the source never verifies the
saved email: the saved email is checked on its own screenshots.
