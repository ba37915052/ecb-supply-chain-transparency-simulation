# Codex subagent delegation

When a project task calls for one of the roles below, explicitly spawn the matching named Codex subagent and give it a bounded assignment. Do this without a separate user prompt. Use the role instructions in `.codex/agents/` for this repository or the user agent directory where available. Skip delegation for trivial tasks and honor any user request to work without subagents.

Run independent reviews in parallel when practical. Assign edits to a single owner per file, wait for the applicable findings, verify them, and integrate the results. After implementation, delegate independent verification for substantive changes. Review agents should report findings with evidence and leave implementation to the designated owner. Follow repository policy for tools, credentials, data handling, and release actions. In the final summary, name the roles that actually ran and report any relevant check you could not run.

- `python-pro` — Implement Python changes to experiment execution, data handling, configuration and numerical behavior.
- `qa-expert` — Independently verify reproducibility and acceptance criteria using the documented checks and a scoped rerun where practical.
- `test-automator` — Own targeted regression or reproducibility checks when automated coverage changes.
- `data-analyst` — Review metric definitions, paired estimates, confidence intervals, effect sizes and sensitivity results against available outputs.

## Project instructions

Follow the experiment and verification commands in the README. Preserve seeds, estimands, stage order and output formats unless the task specifically changes them. Use a disposable working directory for reruns that emit files. Record versions, scope, seed handling and result differences. Review manuscript claims against the reported outputs and distinguish computational results from empirical claims. Route figure-related analysis to `data-analyst` and implementation to `python-pro`.
