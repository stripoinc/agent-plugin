# Images

An image block shows the image at its `src`, a public HTTPS URL. An image comes from one of three
places: an existing hosted URL (reuse it directly), an image the user supplied (host it in the
write target's gallery), or Stripo AI (generate or edit one; the result is hosted in the gallery
by the job itself). Reuse a URL directly only for PNG, JPEG or GIF: email clients do not reliably
show WebP, AVIF or SVG, so pass such an image through `upload_images_from_urls`, which converts
it, and use the URL it returns. Inspection-only requests host nothing and start no image jobs.
Arguments, limits and statuses are in the descriptions of the image tools; this topic covers how
to use them.

## Generate and edit images

Use `generate_image`, `edit_image` and `get_image_job`. If one is unavailable, report the missing
capability and what it means for the requested email.

The start calls take the write target's `id` and `type`. Never use a reference's id unless it is
also the explicit edit or rebuild target. The target's project decides gallery, write access, the
AI image right and the quota. A refusal of that right (`AI image generation is not allowed for
your role…`) stops image jobs: do not retry or switch the project or target; reuse existing
assets or report the missing visual. For a new email, create it once before the first image job
and keep that same email through generation, writing and recovery.

`generate_image` makes one new composition; `edit_image` changes one existing image and keeps the
rest (the source is never modified). Inputs are public HTTPS URLs: a supplied image is hosted
first (see Supplied images). Do not repeat a URL among the references or repeat the edited image
among its references. Generation is not a way to upload or convert an image.

### Brief and references

State in `prompt` the visual's purpose, its display size in the email, subject, composition,
palette, and each reference's role by its order ("reference 1 is the product, reference 2 sets the
palette"). Put text that must appear in the image in quotes. Take facts by regime: an Exact
fallback keeps the source's products, logos, colors and visible copy; Tailored and Creative use
the target's verified products, logos, offers and approved copy. Another brand's reference gives
design, not facts about the target.

Order references by importance, main subject first: generation starts from the first one. Take
them from image-block `src` values, the Business Profile logo or the client's site.

There are no text, mask or alpha controls, so say it in `prompt`: "keep all existing text
unchanged", "replace 'X' with 'Y'" or "no text in the image"; prefer native email text outside the
image. Text in an image is best-effort: check every word letter by letter. Use an edit when the
composition should stay, and name the regions that must not change. Do not AI-edit a transparent
source (logo, cutout) unless the user asks; never regenerate a logo.

Choose the aspect ratio nearest to the email slot and set the displayed width on the image block.
For an edit, leave the ratio out unless the user asks for different proportions. Leave `model` out
to use the server default; never switch models to get around a quota error.

### Jobs and results

Every start call spends AI quota, even for a result you discard, and a repeated call is a new
job. Record each `jobId` with its prompt, references and target in the conversation as soon as it
returns. Start independent jobs together and keep building while they run
([Parallel work](parallel-work.md)). Poll `get_image_job` at its `pollAfterSeconds` and collect
the result promptly: it expires a few minutes after completion. After a polling failure, poll the
same `jobId` again; never repeat the start call. Follow the job's terminal status as its
description says: a quota failure is not retried, a generation failure is retried only with a
changed prompt or references.

Look at every completed image before using it: open its `image.url` in whatever way your
environment allows. Check the requested content, the spelling of any text, branding for the
regime, proportions and crop. Compare an edited image with its source: the regions that should
stay are unchanged, and so are the proportions unless the user asked to change them; never stretch
a result to fit. If you cannot see it, say that the image was not checked. Tell the user which
images are AI-generated.

A completed image is in the gallery, not yet in the email: set it with an `update` of the image
block's `src` (and `altText`). In an existing email, read the image block again after the job and
check that it is still there with the `src` it had before; if it was deleted or its image was
replaced meanwhile, report the conflict and do not overwrite it. A failed write never starts
another image job: reuse the URL.

## Supplied images

An image the user supplied is hosted in the write target's gallery, without AI and without quota.
Use the URL the hosting call returns as `src`.

- **An image file you can reach** (a local file or an attachment your environment stores as a
  file): `prepare_image_upload`, then send the file with an HTTP PUT to the upload link of its
  answer in whatever way your environment allows, before it expires, then `upload_image`. The
  link is a short-lived credential: do not show it to the user.
- **Images on a website** the user pointed to: `upload_images_from_urls`, up to 10 at once.
- **No file is available** (you only see the image) or you cannot send it: ask the user for a
  public URL of the image, or to upload it to the email's gallery in the Stripo editor and share
  its URL. Never pass image bytes or base64 in a tool argument, and never redraw or regenerate a
  supplied image from its description.

Give each image its own file name, and keep each name and final URL apart. When hosting fails,
follow the `instruction` in the answer. After hosting, reuse the final URL in write retries.
