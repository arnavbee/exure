# EcoSecure Agent

EcoSecure is a multi-agent AI system for GitLab Duo Agent Platform that combines:
- Security vulnerability analysis on merge requests
- Pipeline energy/carbon estimation on pipeline completion
- Unified reporting and follow-up actions

## Status
Phase 1 foundation is scaffolded:
- MIT License
- Initial project structure
- Baseline references for security and sustainability inputs

## Repository Structure
```text
.
|-- LICENSE
|-- README.md
|-- TODO.md
|-- agents/
|   |-- action-agent/
|   |-- energy-calculator/
|   |-- reporter/
|   `-- security-scanner/
|-- docs/
|   `-- baseline-references.md
`-- flows/
```

## Agent Directories
- `agents/security-scanner`: MR-triggered security analysis config and prompt assets
- `agents/energy-calculator`: Pipeline-triggered energy/carbon calculation logic
- `agents/reporter`: Unified markdown report composition
- `agents/action-agent`: MR comment + issue creation actions

## Next Milestones
- Phase 2: Build Security Scanner agent config, prompt, and parser
- Phase 3: Implement Energy Calculator formulas and carbon mappings
- Phase 4: Integrate all agents into one resilient Flow
