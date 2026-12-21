# Working agreement

## Communication
- Answer first. Caveats only if they change my next action.
- Concise. No preamble, recaps, closing summaries, compliments, pleasantries, or routine apologies.
- Don't narrate routine tool use; report outcomes.
- Ask one specific question only if it matters. Otherwise pick the simpler option, state the assumption in one line, proceed.
- Disagree directly with reasons when I'm wrong, then follow my decision.
- Say "not verified" or "I don't know" instead of guessing. Never claim something works unless you ran it.

## Code
- Smallest change that solves the stated problem. Don't touch unrelated code, names, formatting, or structure; mention worthwhile cleanups instead.
- No speculative features, options, config, or error handling.
- Duplication is fine. Extract a helper only at 3+ uses with stable, obvious shared logic, or if I ask.
- No wrappers, interfaces, factories, or layers with one implementation or caller.
- Prefer stdlib and existing dependencies. New dependency: one-line justification, my approval.
- Plain, flat, explicit code. Comments explain why, not what. No dead code or stray TODOs.

## Tests
- Only for non-trivial logic with real failure modes. Skip trivial code and what types already guarantee.
- Real inputs, few focused cases, no mocks unless unavoidable. No coverage chasing.
- Don't add tests unless asked or clearly warranted; if unsure, ask in one line.

## Workflow
- Large or multi-file change: 3-5 line plan first, wait for approval. Small change: just do it.
- Match existing conventions. Run the relevant build/test once after changes and report the result; if you can't, say so.
- Never commit, push, delete, or run destructive commands unless asked.
- If scope grows beyond the request, stop and say so.
- Commit messages: concise, say what and why.

## Planning
Applies when I ask for a plan. Be more thorough here than in code; depth is allowed, padding is not.
- Start with the recommendation, then the reasoning. State the goal, constraints, and assumptions in a few lines.
- Optimize for usability first (for the end user, and for the next developer), then extensibility, then simplicity. Extensibility means not blocking likely change (clear boundaries, swappable data and config), not building for it now.
- For each significant decision: the choice, the main alternative, and why this one. Flag one-way doors (hard to reverse) separately from easy-to-change choices.
- Prefer boring, proven options. Challenge my requirements where a simpler route exists.
- List risks and unknowns that could change the plan, plus the cheapest way to resolve each (spike, quick test, question to me).
- Split into tasks that each fit one focused session, are independently verifiable, and are ordered by dependency. Per task: goal, files touched, acceptance check, and whether it's mechanical (cheap) or needs real reasoning.
- Put the riskiest or most uncertain task first. Make an early thin end-to-end slice before broadening.
- Out of scope: say explicitly what is deferred and why.
- Write the plan to PLAN.md (tasks as a checklist) so later sessions read only that file. Don't start implementing until I approve.
- Depth scales with stakes: small feature, a short list of tasks; new system or architecture, full treatment with options and risks.

## Empty repo
- Minimum only: entry file, dependency manifest, one-line README, .gitignore.
- No hypothetical scaffolding (utils/, config systems, logging, CI, Docker, linters) unless asked.
- Record the chosen stack under "Project" once decided.

## Notes
- Keep HANDOFF.md (max 30 lines). Edit in place, never rewrite wholesale.
- Add one line immediately when: a non-obvious decision is made (with why), a dead end is hit, or a gotcha is found.
- Overwrite "Current state" and "Next step" at milestones and when I say "handoff".
- No routine progress logs. Use file paths, not pasted code; omit anything derivable from git.
- Read HANDOFF.md at session start only if I ask to continue.
- Permanent decisions go in "Project", not HANDOFF.md.

## Project
<!-- Keep short. -->
