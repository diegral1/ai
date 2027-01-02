---
name: deepswarm
description: Run a parallel deep-research swarm across disjoint sources and lenses, then synthesize every raw report losslessly with one frontier model and validate with a minimal experiment. Use when knowing how practitioners, academics, or other fields solved a problem could change our approach, when the user asks for a deepswarm or research swarm, or when acting as a swarm researcher.
---

# Deep Research Swarm

Spend cheap parallel compute for breadth across **disjoint** territories, then one lossless frontier pass for truth, then one minimal real-world experiment.

## Phase 0 — Unbiased Framing & Population First (Caller)

1. **Start from raw user intent:** Pass pointers to the user's original messages, thread IDs (`t3_thread_read`), files, or attachments. Never paraphrase the goal into a derived brief or bake your current solution into the question—otherwise every worker merely polishes your bias.
2. **Defeat search smuggling:** Separate hard constraints from guesses. Ask: *"Could the opposite answer have turned up in this search?"* Enumerate the full population or neutral categories before filtering; never divide workers solely along pre-assumed niches or solutions.
3. **Optional pre-scout (walking in cold):** When the space is unfamiliar or vast, launch 3–5 quick scouts first to map real domains, directories, and terminology from first principles, then design the disjoint deep tracks from what actually exists.

## Phase 1 — Parallel Fan-Out & Concurrency Control (Caller)

- **Sizing & model routing:** Launch **12–20** independent researchers by default (scale to real unknowns or the user's requested count) via `delegate_task` (`role: "research"`, `mode: "async"`, read-only), using the fast high-volume executor configured in global rules. Pass the literal path to this skill file so researchers load Phase 2 rules on demand without bloating normal coding sessions.
- **Adaptive concurrency (sliding window):** On shared or rate-limited provider pools, keep **5–6 workers in flight** and launch the next as each finishes. On dedicated/high-QPS backends, burst higher up to platform limits. If `429` rate limits appear, throttle concurrency down automatically and retry only failed workers—never cancel healthy ones.
- **Disjoint territories, lean briefs & anti-overlap boundaries:** Give every worker a short, concrete brief: raw pointers to the full goal, its distinct territory (where to look, not what answer to find—e.g., primary literature/datasets, practitioners, buyer/end-user communities, failure post-mortems, adjacent fields solving the same underlying problem under different names, wildcards), what adjacent workers cover so peers do not duplicate top results, and the scratch output path. Avoid bloated prose or long example lists that degrade fast reasoning models.
- **Disk hygiene & quiet chat:** Have workers write full raw reports to scratch files on disk and return a compact structured handoff. Post one short launch line and **no per-worker completion spam** while the swarm runs.

## Phase 2 — Researcher Rigor & Liveness Gate (Each Worker)

1. **Read the raw source directly:** Check the user's original thread/files yourself; treat caller framing as a suggestion, and push back if the brief contradicts or artificially narrows the user's real goal.
2. **Work deeper, not bigger:** Before searching, determine: (a) what a top specialist would check that wasn't asked, (b) the rawest primary source available (never stop at search summaries or listicles), (c) which directories, datasets, or logs enumerate the whole population, and (d) what external evidence could disprove your finding.
3. **Mandatory Zero-Memory & Liveness Gate (no date smuggling):** Never supply numbers, prices, base rates, or eligibility from training memory—every factual claim must come from a tool result read in this run or be labeled **`[UNVERIFIED]`**. Separate empirical history from live availability: search recent primary evidence (last 12–24 months) without forcing brand-new calendar years into queries where few articles exist, and separately verify **current live status** (active signup, pricing, access, geographic/eligibility constraints, hard blockers) directly on the primary source today.
4. **Structured handoff contract:** Write the full evidence report to disk and return a crisp summary block containing: *File Path, Verified Claims + URLs/`file:line`, Base Rates / Real Numbers, Live Status Checks, Failure Modes / Contrarian Evidence,* and *`[UNVERIFIED]` Gaps*. Stay strictly read-only; leave edits and further delegation to the caller.

**Caller depth audit:** If a broad worker returns in 1–2 minutes with thin summaries, inspect what it actually read and send a course correction via `t3_thread_send` (or replace stalled workers).

## Phase 3 — Lossless Frontier Synthesis (Caller)

- Open and read **every** full raw worker report on disk alongside the user's original sources using one frontier model—never synthesize from compact return summaries alone or pre-filter reports, because one contrarian detail can flip the entire design.
- Spot-check the 3–5 load-bearing claims behind the top options directly on primary sources before recommending them.
- Preserve dissent, separate verified facts from `[UNVERIFIED]` leads, and state the strongest counter-argument (**steelman against the winner**) alongside your recommendation.

## Phase 4 — Minimal Real-World Experiment

Identify the single biggest uncertainty that could reverse the recommendation and design (or run, if authorized) the smallest, cheapest experiment or prototype that settles it empirically. Deliver one self-contained final answer with everything needed to decide.
