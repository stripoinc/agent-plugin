# Images

An image block shows the image at `settings.src`, a public HTTPS URL. Images come from three
places: an existing hosted URL (reuse it directly), an image the user supplied (host it in the
email's gallery), or Stripo AI (generate or edit one). Inspection-only requests must not upload
images or start image jobs: collecting a completed job hosts its PNG in the gallery.

## Generate and edit images

Use `generate_image`, `edit_image` and `get_image_job`. If one is unavailable, report the
missing capability and its effect on the requested email.

Both start calls take the write target's positive `id` and `type`. Never use a reference's id
as the target unless it is also the explicit edit or rebuild target. The target's project
decides gallery ownership, write access, the AI image right and quota. A refusal for that right
(`AI image generation is not allowed for your role…`) stops image jobs: do not retry or switch
the project or target; reuse authorized assets, or report the missing visual. For a new
email that needs AI visuals, create it once before starting image jobs and keep that same email
through generation, writing and recovery.

| Operation | Arguments and choice |
| --- | --- |
| `generate_image` | `prompt, id, type, aspectRatio?, referenceImageUrls?, model?`. One new composition, optionally guided by up to 5 reference images. |
| `edit_image` | `prompt, imageUrl, id, type, referenceImageUrls?, aspectRatio?, model?`. Change one existing image while keeping the rest; up to 4 more references. The source is never modified. |
| `get_image_job` | `jobId`. Poll the started job and obtain its hosted result. |

Inputs are authorized public HTTPS URLs of PNG, JPEG or WebP images, up to 20 MB each. Do not
repeat a URL among the references or repeat `imageUrl` in an edit's references. A supplied image
must be hosted first (see Supplied images). Generation is not a lossless upload or
conversion path.

### Brief and references

State in `prompt` the visual's purpose, its display size in the email, subject, composition,
palette, and each reference's role by its order ("reference 1 is the product, reference 2 sets
the palette"). Put text that must appear in the image in quotes. Take facts by regime: an Exact
fallback keeps the source's products, logos, colors and visible copy; Tailored and Creative use
verified target products, logos, offers and approved copy. Another brand's reference supplies
design evidence, not facts about the target.

Order references by importance and put the main subject first: with references, generation
starts from the first one. Collect them from image-block `src` values, the Business Profile logo
or the client's site.

The tools have no text, mask or alpha controls, so state them in `prompt`: "keep all existing
text unchanged", "replace 'X' with 'Y'", or "no text in the image"; prefer native email text
outside the image. Text rendering is best-effort: check every word letter by letter. Use a
bounded edit when the existing composition should stay and name the regions that must not
change. Do not AI-edit a transparent source (logo, cutout) unless the user asks; never
regenerate a logo.

`aspectRatio` accepts `1:1` (1024x1024), `3:2` (1536x1024), `2:3` (1024x1536), `16:9`
(1792x1024) or `9:16` (1024x1792). Generation defaults to `1:1`; choose the ratio nearest to the
email slot and set the displayed width on the image block. For an edit omit it unless a
proportion change is requested. Omit `model` to use the server default. Each model has its own
project quota; do not switch models to get around a quota error.

### Jobs and results

Every start call consumes project AI quota, even for a discarded result, and a repeated call is
a new job. Record `jobId` as soon as it is returned, with the prompt, references and target, in
the conversation. Start independent jobs together and keep working while they run (see
[Parallel work](parallel-work.md)). While `status=running`, call `get_image_job(jobId)` after
`pollAfterSeconds`; generation usually takes 20–90 seconds. Poll promptly: an uncollected result
expires 5 minutes after completion. After a transient polling failure, retry the same `jobId`,
not the start call.

| Result | Next step |
| --- | --- |
| `completed` | `image` has `url`, `width`, `height` and `bytes`. Look at the image, then use `image.url` directly. |
| `failed` / `quota_exceeded` | Report `error.details.reason`. `SUBSCRIPTION_LIMITS_REACHED` is the billing-period limit; `DAILY_LIMITS_REACHED` the daily cap. Do not retry. |
| `failed` / `generation_failed` | Report it. A new attempt must change the prompt or references and spends quota again. |
| `expired` | The result is gone. A replacement is a new quota-consuming job. |

Review every completed image before use: requested content, spelling of any text, branding for
the regime, proportions and crop. Tell the user which images are AI-generated.

A completed image is in the gallery, not yet in the email: set it with an `update` of the image
block's `settings.src` (and `settings.altText`). For a replacement in an existing email, read the
structure again after the job and check that the image block is still there; if it was deleted
meanwhile, report the conflict. A failed write must not start another image job: reuse the URL.

## Supplied images

An image is hosted in the gallery of the write target. The answer's `data.url` is the permanent
URL to use as `src`. Hosting does not consume AI quota and never
calls `generate_image` or `edit_image`.

- **An image file you can reach** (a local file or an attachment your environment stores as a
  file): `prepare_image_upload(id, type, name)`, then send the file with an HTTP PUT to
  `uploads[0].uploadUrl` of its answer in whatever way your environment allows, before `expiresAt`, then
  `upload_image(id, type, uploadSessionId, name)`. The url is a short-lived credential: do not
  show it to the user.
- **Images on a website** the user pointed to: `upload_images_from_urls(id, type, urls)` hosts
  up to 10 at once and converts WebP, AVIF and SVG.
- **No file is available** (you only see the image) or you cannot send it: ask the user for a
  public URL of the image, or to upload it to the email's gallery in the Stripo editor and share
  its URL. Never pass image bytes or base64 in a tool argument, and never redraw or regenerate a
  supplied image from its description.

Stripo accepts PNG, JPEG and GIF, judged by the actual bytes. PNG and GIF are limited to
4000x4000 pixels by default. Give each image its own file name. A failure comes back as
`{error_code, reason, instruction}`; follow the instruction.

For multiple images keep each name and final URL apart. After hosting, reuse the final URL in
write retries.
