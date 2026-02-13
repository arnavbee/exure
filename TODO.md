# EcoSecure TODO

## Summary
Create a single Markdown checklist grouped by feature, tagged by week, with actionable implementation steps for each feature in the EcoSecure plan.

## File Target and Format
- Path: `/Users/arnavbsingh/Downloads/exure/TODO.md`
- Format: Markdown checklist (`- [ ]`)
- Grouping: By feature
- Tagging: Prefix each checklist item with week tags like `[W1]`, `[W2]`, etc.
- Order: Setup first, core agents, flow integration, polish/docs, submission

## Foundation & Platform Setup
- [ ] [W1] Join GitLab hackathon Discord and confirm office hours availability.
- [ ] [W1] Submit Duo Agent Platform access form with EcoSecure concept.
- [ ] [W1] Review Duo Agent docs for triggers, tools, context, and flow orchestration.
- [x] [W1] Create initial repository scaffold (license, README stub, agent config folders).
- [x] [W1] Collect and record baseline references (OWASP Top 10, Electricity Maps, pricing assumptions).

## Feature: Security Scanner Agent
- [ ] [W2] Define Security Scanner YAML with MR opened/updated trigger.
- [ ] [W2] Finalize Anthropic prompt for OWASP-focused vulnerability detection.
- [ ] [W2] Define vulnerability JSON schema (`severity`, `category`, `file`, `line_start`, `line_end`, `description`, `suggestion`).
- [ ] [W2] Implement parser/validator for model output to structured findings.
- [ ] [W2] Build test corpus with intentional vulnerabilities (SQLi, XSS, credentials, traversal, deserialization).
- [ ] [W2] Tune prompt to reduce false positives and document tuning decisions.

## Feature: Energy Calculator Agent
- [ ] [W3] Define Energy Calculator YAML with pipeline completed trigger.
- [ ] [W3] Implement energy formulas for shared and specific runners.
- [ ] [W3] Implement carbon calculation using region-based CI defaults.
- [ ] [W3] Implement pipeline cost estimation using selected pricing constants.
- [ ] [W3] Add baseline comparison vs historical pipeline metrics.
- [ ] [W3] Validate outputs across single-job, multi-stage, matrix, and long-running pipelines.

## Feature: Reporter Agent
- [ ] [W4] Define Reporter YAML depending on Security Scanner + Energy Calculator outputs.
- [ ] [W4] Design report prompt to produce unified Markdown summary.
- [ ] [W4] Implement report sections: executive summary, severity breakdown, energy/carbon metrics, recommendations.
- [ ] [W4] Add formatting standards for clear readability and consistent structure.

## Feature: Action Agent
- [ ] [W4] Define Action Agent YAML depending on Reporter completion.
- [ ] [W4] Implement MR comment publishing with full report payload.
- [ ] [W4] Implement conditional issue creation for Critical/High vulnerabilities only.
- [ ] [W4] Implement metrics logging hooks for historical trend analysis.

## Feature: Flow Orchestration & Resilience
- [ ] [W4] Define full Flow YAML with triggers, dependencies, and data handoff.
- [ ] [W4] Implement conditional routing and failure handling between agents.
- [ ] [W4] Implement graceful degradation rules (security-only or energy-only partial output).
- [ ] [W4] Run end-to-end test from MR trigger to posted action artifacts.

## Feature: Polish, UX, and Documentation
- [ ] [W5] Improve report visual style (severity emphasis, concise summaries, metric highlights).
- [ ] [W5] Add robust error handling for API limits, missing data, parse failures, and timeouts.
- [ ] [W5] Write complete README (setup, config, troubleshooting, usage).
- [ ] [W5] Add inline technical rationale for formulas, prompt design, and detection approach.
- [ ] [W5] Add sample output artifacts for security-only, energy-only, and combined scenarios.

## Feature: Submission Package
- [ ] [W6] Produce 3-minute demo video showing full trigger-to-action flow.
- [ ] [W6] Write Devpost description (problem, solution, architecture, impact).
- [ ] [W6] Execute final validation checklist against all hackathon requirements.
- [ ] [W6] Confirm repository compliance (public, MIT license, runnable instructions).
- [ ] [W6] Submit before target date buffer and reserve time for last-mile fixes.

## Cross-Cutting Risk Mitigation
- [ ] [W1-W6] Track platform access risk and maintain fallback schedule.
- [ ] [W2-W6] Monitor Anthropic rate limits and apply batching/caching strategy.
- [ ] [W2-W6] Monitor false-positive rate and periodically recalibrate prompts.
- [ ] [W5-W6] Start video production early and keep backup recording/edit workflow.

## Important Public APIs / Interfaces / Types
- No external/public API contract changes are introduced by this task.
- Internal artifact conventions to enforce in `TODO.md`:
- Week tags: `[W1]`...`[W6]`
- Task format: `- [ ] [W#] <actionable step>`
- Feature section naming: `## Feature: <name>` for core agent features

## Test Cases and Scenarios
- Verify `/Users/arnavbsingh/Downloads/exure/TODO.md` exists.
- Verify all four core agents have dedicated feature sections with multiple actionable steps.
- Verify each checklist item has a week tag.
- Verify all major plan areas are represented: setup, agents, integration, polish, submission, risk.
- Verify tasks are implementation-ready (specific verb + artifact/outcome).
- Verify Markdown renders cleanly in Git platforms with checkboxes.

## Assumptions and Defaults
- Defaulted to a single file at repo root: `TODO.md`.
- Defaulted to Markdown checklist format.
- Defaulted to feature-first grouping with week tags (hybrid style).
- No code or config edits are included in this task; only planning artifact generation is in scope.
