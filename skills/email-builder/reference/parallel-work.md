# Parallel work

This is the shared execution contract for email creation and editing. Read it before the first
MCP call. Work in the main conversation by default, with parallel tool calls for independent
operations. Subagents are optional and have two uses: studying references and waiting for
asynchronous jobs, so that this work does not fill the main context. Everything else stays in the
main conversation; a subagent's availability alone is not a reason to use one.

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
independent reference analysis, planning, the general settings and the skeleton in the main
conversation. Poll existing jobs at the provider's intervals and collect
results before expiry; do not leave jobs unpolled during a long step. If the host blocks until
a tool returns, resume the workflow when it does. The polling may go to a subagent, as described
below.

- Creation: write the skeleton and the text content while images render; image blocks keep
  their default `src` until the completed result is inspected, then one `update` sets `src`
  and `altText`.
- Editing: write the other changes while images render, then set the image once its URL is
  known, after checking in a fresh structure that the image block still exists.
- CREATE and each `patch_document_state` call stay single and in workflow order; never run two
  writes for one email at once.

## Optional subagents

When the host supports subagents, they may take two kinds of work, to keep it out of the main
context:

- **Studying references**: a website, an email from another provider, HTML/CSS, images,
  screenshots or a reference email. The subagent reads the source and returns only what the plan
  needs: structure, copy, measurements, colors, asset URLs and destinations.
- **Waiting for asynchronous jobs**: polling image jobs the main conversation has started until
  each reaches a terminal status, and returning the status and the hosted URL of each.

Everything else is done in the main conversation: resolving the target, planning, every write,
the screenshot checks and talking to the user.

The main conversation owns calls with remote effects: creating an email, hosting uploads,
starting image jobs and writes. It records identities, checks subagent results and decides
retries. A subagent never starts, repeats or replaces a call with remote effects and never asks
the user; it returns facts and open questions, not decisions. Collecting a job the main
conversation started is the one such call it may make.

Give each subagent a compact, self-contained task: exact identifiers, tool names, only the topic
files it needs and the result shape. Assign each image job to one poller.
If a subagent returns without a terminal status or cannot reach the tools, take back its jobs and
resume polling. Look at each image yourself before using it or reporting completion. Wait for a
required subagent result at the image and write join points above.
