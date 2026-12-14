---
name: email-model-editor
description: "Edit an existing Stripo email/template: document title and preheader, copy, links, images, AI image generation/editing, theme/style, and block additions, removals, moves or duplication. Changes the native editable email through Stripo MCP operations and checks the result on screenshots. Use email-from-reference for new emails/full rebuilds. Not for raw HTML, translation, sending/scheduling, external metadata (subject, sender, name, project or folder), or content without a native model."
---

# Email Model Editor

Edit content, styles and structure of an existing email or template without flattening it to
HTML. Use `email-from-reference` for a new email or a full rebuild.

## Work through Stripo MCP

All reading and writing goes through the connected Stripo MCP. **Start with
`get_document_state_rules`**: it returns the rules for changing an email (levels, operations,
value semantics, editor limits) and the names of the schema parts;
`get_document_state_schema(parts)` returns the fields of the element types you change. Follow
those rules; this skill does not repeat them. Read them once per session, and read the rules and
the schema part of an element again when a write refuses an operation because a field is unknown
or a value has the wrong format.

Keep `(id, type)` together on every call: `type` is `EMAIL` or `TEMPLATE`. The structure gives
raw element ids; `get_document_element_state` and `patch_document_state` address an element with
its level prefix (`block.<id>`, `structure.<id>`, `stripe.<id>`, `column.<id>`,
`container.<id>`) or by a fixed address (`metadata`, `resources`, `settings`,
`settings.<section>`). The email's content comes back inline, and `get_screenshot`
with `includeImages=true` returns the PNG images in its answer: look at them. Its `screenshots`
list also gives a temporary `downloadUrl` of each PNG: when the answer shows no images, get the
PNGs from there in whatever way your environment allows. If you saw neither, say that the visual
check was not done; never claim it from the links.

| Stage | Read when needed |
| --- | --- |
| Text or colors | [Color consistency](reference/color-consistency.md) before changing text markup, colors or backgrounds, or inserting text. |
| Images | [Images](reference/images.md) before replacing, generating, editing or hosting an image. |
| Parallel work | [Parallel work](reference/parallel-work.md) when image jobs run during an edit. |

## Workflow

1. `get_document_state_rules`.
2. `get_screenshot` (`includeImages=true`) of the target and `get_document_structure`: find the elements the request
   names by their `preview` and position. Ask when the request is ambiguous between several
   elements.
3. `get_document_element_state(id, ids)` for the elements you change, when the change depends
   on their current values (a color next to the current one, a text with inline markup you keep).
4. `patch_document_state` with only the operations the request needs: `update` sends only the
   changed fields; `insert`, `move`, `duplicate`, `delete` change the structure. One call for a
   small edit; for a larger one, structure first, then content.
5. `get_screenshot` (`includeImages=true`, `BOTH` unless the change is metadata only): look at the images and check the
   result on them. A preheader or title change is checked with
   `get_document_element_state` on `metadata`.

A refused call comes back with `code`, `message` and `details`; `details.operationIndex` names
the refused operation. Nothing was written: fix that operation and send the whole call again.
After `STALE_DOCUMENT_STATE`, read the structure again and send the operations only if they
still fit it; after `WRITE_UNCONFIRMED`, read the structure before retrying. If an element you meant to change is gone, report the conflict
instead of recreating or retargeting it.

## Invariants

- Change only what the request asks for. Leave unrelated text, links, images, settings and
  structure as they are.
- A text change keeps the block's inline markup, links and colors unless the request changes
  them.
- An element that the structure marks `locked` is not changed, and this connection cannot unlock
  it (`BLOCK_LOCKED`, `PERMISSION_DENIED`): report it and ask the user to unlock it in the Stripo
  editor if the change is needed. Blocks the rules restrict (timer, video, extensions) are
  changed only as the rules allow.
- A replaced image: host the new one first, then set its `src` (and `altText` when the content
  changed). Keep the original if hosting fails; do not regenerate a supplied image.
- A successful write is not completion: check the saved result on fresh screenshots.

## Progress

Tell the user in words how the work is going, in the language they write in: what you found
("The email has 8 sections and 31 blocks"), what you changed and what comes next. Keep JSON, ids
and URLs out of these updates.

## Boundaries

- Do not create, clone, translate, send, schedule, activate or delete an email.
- Change only native content and metadata (title, preheader); the email's name, subject,
  project and folder are not part of its content.
- Do not use compiled HTML as the editable source.
- Do not configure MCP endpoints, authentication or credentials.
- Use `email-from-reference` for a new email.
