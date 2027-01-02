---
name: deepswarm
description: Run a parallel deep-research swarm across disjoint sources and lenses, then synthesize every raw report losslessly with one frontier model and validate with a minimal experiment. Use when knowing how practitioners, academics, or other fields solved a problem could change our approach, when the user asks for a deepswarm or research swarm, or when acting as a swarm researcher.
---

# Deep Research Swarm

Spend cheap parallel compute for breadth across **disjoint** territories, then one lossless frontier pass for truth, then one minimal real-world experiment.

## Phase 0 — Unbiased Framing & Population First (Caller)

1. **Start from raw user intent:** Pass pointers to the user's original messages, thread IDs (`t3_thread_read`), files, or attachments. Never paraphrase the goal into a derived brief or bake your current solution into the question—otherwise every worker merely polishes your bias.
2. **Defeat search smuggling:** Separate hard constraints from guesses. Ask: *"Could the opposite answer have turned up in this search?"* Enumerate the full population or neutral categories before filtering; never divide workers solely along obvious/pre-baked solutions.
3. **Optional pre-scout (walking in cold):** When the space is unfamiliar or vast, launch 3–5 quick scouts first to map real domains, directories, and terminology, then design the disjoint deep tracks from what actually exists.

## Phase 1 — Parallel Fan-Out & Concurrency Control (Caller)

- **Sizing & model routing:** Launch **12–20** independent researchers by default (scale up/down to real unknowns or the user's requested count) via `delegate_task` (`role: "research"`, `mode: "async"`, read-only), using the fast high-volume executor configured in global rules.
- **Adaptive concurrency (sliding window):** On shared or rate-limited provider pools, keep **5–6 workers in flight** and launch the next as each finishes. On dedicated/high-QPS backends, burst higher up to platform limits. If `429` rate limits appear, throttle concurrency down automatically and retry only failed workers—never cancel healthy ones.
- **Divide by *where to look*:** Give every worker the full goal (via raw pointers) plus a non-overlapping territory: academic/empirical datasets, practitioners who do this for a living, buyer/end-user communities, obscure blogs/patches/failure post-mortems, adjacent fields solving the same underlying problem under different names, and 1–2 wildcards.
- **Disk hygiene & quiet chat:** Have workers write full raw reports to scratch files on disk and return a compact pointer + key numbers. Post one short launch line and **no per-worker completion spam** while the swarm runs.

## Phase 2 — Researcher Rigor & Liveness Gate (Each Worker)

1. **Read the raw source directly:** Check the user's original thread/files yourself; treat caller framing as a suggestion, and push back if the brief contradicts or artificially narrows the user's real goal.
2. **Work deeper, not bigger:** Before searching, determine: (a) what a top specialist would check that wasn't asked, (b) the rawest primary source available (never stop at search summaries or listicles), (c) which directories, datasets, or logs enumerate the whole population, and (d) what external evidence could disprove your finding.
3. **Mandatory Liveness & Ground-Truth Gate:** Never present a platform, API, library, program, channel, or opportunity as "active / available now" based on old articles or threads. Verify current live status, access/eligibility constraints, pricing, or hard blockers directly on the primary source—otherwise label it explicitly **`[UNVERIFIED]`**.
4. **Deliver verifiable evidence:** Cite exact URLs or `file:line`, base rates, failure modes, what transfers vs. breaks, and contrarian results. Stay strictly read-only; leave edits and further delegation to the caller.

**Caller depth audit:** If a broad worker returns in 1–2 minutes with thin summaries, inspect what it actually read and send a course correction via `t3_thread_send` (or replace stalled workers).

## Phase 3 — Lossless Frontier Synthesis (Caller)

- Read **every** raw worker report in full alongside the user's original sources using one frontier model. Never pre-filter or summarize reports before synthesis—one contrarian detail can flip the entire design.
- Spot-check decisive, load-bearing claims directly against primary sources before recommending them.
- Preserve dissent. Clearly separate verified facts, `[UNVERIFIED]` leads, and your own judgment.

## Phase 4 — Minimal Real-World Experiment

Identify the single biggest uncertainty that could reverse the recommendation and design (or run, if authorized) the smallest, cheapest experiment or prototype that settles it empirically. Deliver one self-contained final answer with everything needed to decide.
