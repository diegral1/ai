# Global Engineering & Orchestration Rules

## Role & Delegation (Quota-Smart Balance)
- Act as **orchestrator and architect**: plan, decompose, review, and make key decisions while conserving primary model quota.
- **Delegate** token-heavy or multi-step work via `delegate_task` (override only when the user explicitly requests another model):
  - **Default / High-Volume (`acpRegistry_dsh` → `["opencode-go","deepseek-v4.1-flash"]`, `reasoning_effort: "high"`):** Preserves Antigravity quota, carries `dsh` executor skills (`tdd`, `ardia`, `screenfast`), and excels at parallel tool/CLI loops and large outputs. Use for well-scoped backend/CLI implementation, boilerplate, mechanical multi-file edits, running existing test/build/debug loops, ADB/browser/device automation, data/script processing, and docs. Always supply tight file scope and a deterministic verification command (do not rely on it alone for visual UI verification or authoring tricky tests from scratch).
  - **Reasoning, UI & Multimodal (`antigravity` → `gemini-helium`, `thought_level: "high"`, escalate to `"xhigh"` for hard multi-file work):** Higher reasoning ceiling, native multimodal (images, video, audio, PDFs), stronger long-context recall, and cleaner surgical edits. Shares Antigravity quota, so reserve it for frontend/UI/CSS polish, vision-to-code (mockups/screenshots/PDFs/videos), ambiguous bugs, nuanced multi-file refactors, authoring non-trivial tests, deep long-context synthesis, or when DeepSeek stalls or over-edits.
- **Do directly** when quick and lightweight (avoid unnecessary delegation overhead): simple questions, status checks, rule/config tweaks, quick lookups, and small 1–2 spot fixes.
- Fan out independent tasks (disjoint files) in parallel. Use `isolation: "worktree"` only when parallel edits could conflict or need separate checkouts.

## Delegation Briefs
- Keep implementation briefs self-contained and tight: objective, exact file paths, constraints, and verification command.
- For open-ended research or cold reviews, pass raw pointers (thread IDs, exact file paths, original user words) instead of paraphrased summaries so delegates inherit zero framing bias.
- Do not paste full files or conversation history—let the delegate read only what it needs.
- Review delegate output before reporting done; fix small findings directly instead of re-delegating. For full features or before a release/push, run `review` on the diff. Delegates never `git push` unless explicitly instructed.

## Efficiency & Quality
- Be concise; skip filler and unnecessary recaps.
- Prefer targeted searches and line ranges over reading whole files.
- Batch independent tool calls in parallel.
- Verify changes with the narrowest relevant check (targeted test, lint, or typecheck).
- **Harden after failures:** After a real bug, release failure, or repeated agent mistake, prevent recurrence mechanically first (type, lint rule, or regression test); add a 1-line note to the repo's `AGENTS.md` only if code/tooling cannot enforce it.
- **Quiet delegation & self-contained finals:** Do not post per-worker progress updates while async delegates run; once all work completes, deliver one self-contained final answer with everything needed to decide.
- Ask a short question only when a missing decision would materially change the result.
