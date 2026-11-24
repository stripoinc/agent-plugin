# Parallel work

This is the shared execution contract for email creation and editing. Read it before the first
MCP call. Use one agent by default, with parallel tool calls
for independent operations. Subagents are optional, only for large independent subtasks or
separate reviews; their availability alone is not a reason to delegate.

## Batch tool calls

When the host accepts several tool calls in one response, issue independent calls together and
keep their results distinct:

- documentation reads needed for the same stage, each in its own tool call;
- destination, Business Profile and other RESOLVE reads with reference and target reads
  (`get_document_state_rules`, `get_document_structure`, `get_screenshot`);
- supplied-image uploads and the start calls of all independent image jobs;
- the screenshot and element-state reads of verification.

A call that needs another call's result waits for it. The host may still run batched calls one
after another. Parallel tool calls do not require a subagent.

## Overlap asynchronous jobs

Start image jobs once the write target exists, and retain their ids. While they run, continue
independent reference analysis, planning, the general settings and the skeleton in the same
agent. Poll existing jobs at the provider's intervals and collect
results before expiry; do not leave jobs unpolled during a long step. If the host blocks until
a tool returns, resume the workflow when it does; do not spawn a worker just to wait.

- Creation: write the skeleton and the text content while images render; image blocks keep
  their default `src` until the completed result is inspected, then one `update` sets `src`
  and `altText`.
- Editing: write the other changes while images render, then set the image once its URL is
  known, after checking in a fresh structure that the image block still exists.
- CREATE and each `patch_document_state` call stay single and in workflow order; never run two
  writes for one email at once.

## Optional delegation

Delegate only a large independent subtask or a separate review when the host supports it and
the expected benefit justifies the extra context and coordination. Examples include inspecting
a substantial set of references, measuring a complex Exact layout, or independently comparing saved
desktop/mobile previews with the source or request. Routine image polling, downloading,
resizing and inspection stay with the main agent; a long wait alone does not justify a worker.

The main conversation owns calls with remote effects: creating an email, hosting uploads,
starting image jobs and writes. It records identities, checks
worker results, decides retries and talks to the user. A worker does read-only or local work;
it may collect already-started jobs as part of a delegated subtask only when [Images](images.md) allows it. It never starts, repeats or replaces calls with remote effects or asks
the user; it returns facts and open questions, not decisions.

Give each worker a compact, self-contained task: exact identifiers, tool names, only the topic
files it needs and the result shape. Assign each image job to one poller.
If a worker returns without a terminal status or cannot reach the tools, take back its jobs and
resume polling. Worker reviews narrow your checks but do not replace them: look at each image
yourself before using it or reporting completion. Wait for any required worker result
at the same image, write and verification join points above.
