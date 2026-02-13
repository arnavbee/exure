# Baseline References

This document captures Phase 1 baseline references and default assumptions used by EcoSecure.

## Security References
- OWASP Top 10: https://owasp.org/www-project-top-ten/
- GitLab Duo Agent Platform docs: https://docs.gitlab.com/ee/duo_agent_platform/
- GitLab Flow docs: https://docs.gitlab.com/ee/duo_agent_platform/flows/

## Sustainability References
- Electricity Maps API (free tier): https://www.electricitymaps.com/free-tier-api/
- Cloud carbon accounting methodology (reference source for conservative assumptions): https://cloud.google.com/carbon-footprint/docs/methodology

## Initial Constants (Planned Defaults)
- Shared runner power: `0.025 kW`
- Carbon intensity defaults:
- US average: `417 gCO2/kWh`
- EU average: `255 gCO2/kWh`
- Global average: `475 gCO2/kWh`
- Example compute cost assumptions:
- AWS us-east-1 equivalent: `~$0.10/hour`
- GCP us-central1 equivalent: `~$0.08/hour`
- GitLab shared runners over free tier: `$0.015/min`

## Notes
- Values above are Phase 1 baselines and should be validated during implementation.
- Region mapping and historical baseline logic will be defined in later phases.
