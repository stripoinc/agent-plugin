# Parallel work

Read this before the first MCP call of a creation or rebuild. Work in the main conversation, with
parallel tool calls for independent operations. Subagents are optional and have two uses only:
studying references and waiting for image jobs, so that this work does not fill the main
context. A subagent being available is not a reason to use one.

## Batch tool calls

When the host accepts several tool calls in one response, send independent calls together and
keep their results apart:

- the topic files needed for the same stage, each in its own tool call;
- RESOLVE reads (`whoami`, `find_projects`, `get_business_profile`, `list_merge_tags`) with
  `get_document_state_rules` and the reads of references and of a rebuild target;
- supplied-image uploads and the start calls of all independent image jobs;
- the screenshot and element-state reads of verification.

A call that needs another call's result waits for it. The host may still run batched calls one
after another.

## Overlap image jobs

Image jobs start right after CREATE (or, in an edit, as soon as the image is known to be
needed). While they run, write the general settings, the skeleton and the text content. Poll the
jobs at their `pollAfterSeconds` between those steps and collect each result before it expires;
do not leave jobs unpolled during a long step. If the host blocks until a tool returns, carry on
when it does.

- Image blocks keep their default `src` until the result is collected and you have looked at it;
  then one `update` sets `src` and `altText`.
- In an edit, set the image only after checking that the image block is still there with its
  earlier `src` ([Images](images.md#jobs-and-results)).
- CREATE and every `patch_document_state` call stay single and in workflow order; never run two
  writes to one email at once.

## Optional subagents

When the host supports subagents, they may take two kinds of work:

- **Studying references**: a website, an email from another provider, HTML/CSS, images,
  screenshots or a reference email. The subagent reads the source and returns only what the plan
  needs: structure, copy, measurements, colors, asset URLs and destinations.
- **Waiting for image jobs**: polling jobs the main conversation started until each reaches a
  terminal status, and returning each status and hosted URL.

Everything else stays in the main conversation: resolving the target, planning, every write, the
screenshot checks and talking to the user.

The main conversation owns every call with remote effects: creating an email, hosting uploads,
starting image jobs and writes. A subagent never starts, repeats or replaces such a call and never
asks the user; it returns facts and open questions, not decisions. Polling a job the main
conversation started is the one tool call of the image tools it may make.

Give each subagent a compact, self-contained task: exact ids, tool names, only the topic files it
needs and the shape of its answer. Give each image job to one poller. If a subagent returns
without a terminal status or cannot reach the tools, take its jobs back and poll them yourself.
Look at each image yourself before using it.
