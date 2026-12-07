# November 2026 progress

Phase B (Power Platform ALM) and the start of Phase C (Azure). Full entries are in the [decision log](decision-log.md) (DEC-46 to DEC-50 and the build log).

## Done

- **Custom solution (2 Nov).** The agent, five flows and the Food Item table were moved into one solution with its own publisher, so they move between environments together.
- **Environment variables, partly (DEC-46).** Five variables (the SharePoint site and four lists) are in the solution and set on import. The agent flow designer can't use them in SharePoint steps, so the flows still hold the site address and are repointed by hand after an import.
- **Model switched to GPT-6 Astra (DEC-48).** On the same prompt, Astra reported the validation result honestly in every run (5 of 5 by 10 Nov, including honest FAILs by 0.3 g and 1.9 g of protein). GPT-5 Chat did so in 4 of 7 and fabricated a PASS twice.
- **Published to Microsoft Teams** with Entra ID sign-in (Authenticate with Microsoft).
- **Test environment and managed import (DEC-49, 10 Nov).** Managed solution 1.0.0.3 imported into a second Developer environment, with the Food Item rows loaded by CSV. The golden case GS-06 gave identical totals to dev, and a full agent run worked through the imported flows. Findings: a managed flow can't be tested in the designer, and the agent shows "Read-only" in test.
- **Azure AI Search for the guidance (DEC-50, 12 Nov).** The PDF sits in private Blob Storage and is chunked and embedded (text-embedding-3-small) into the `guidance` index. The agent reads it through the Azure AI Search connector's read-only vector search action, because this Copilot Studio layout has no Azure AI Search option under Knowledge. This fixed the long-running "could not retrieve the PDF" error. See [azure-search-setup.md](azure-search-setup.md).

## Designed, not built

- **Enforced validation (DEC-47).** Prompt rules can't guarantee the agent calls the validation flow or reports it honestly (AR-4, AR-8). The design: one "Create meal plan" workflow that drafts and validates in a loop of at most two passes and is the agent's only tool. Not built, because this layout has no Topics or Prompt tool and the agent flow designer proved fragile.

## Known gap

- **Protein is invisible on a PASS.** The flow checks daily protein (70–80 g) but only reports it in `issues` on a FAIL, so a passing check returns no protein numbers. Every agent run flagged this. The fix (return each day's protein total) was not made before the trial ended.

## Not completed before the trial ended

- Content Safety Prompt Shields on the injection tests
- DLP policy, conversation analytics and Purview
- Dev → test pipeline, and the 1.0.0.4 upgrade to test
- Golden set rerun after the November changes
- Managed identity and Key Vault in place of keys
- Phase C pro-code work: validation as a Python Azure Function, Foundry evaluation (LLM vs SLM), Bicep and GitHub Actions

## What I'd do next

1. Return each day's protein total from the validation flow, then rerun the golden set.
2. Move validation into a tested Python function, with unit tests and CI.
3. Build the enforced-validation design, so validation is guaranteed by orchestration, not requested in the prompt.
4. Define the infrastructure in Bicep, deploy with GitHub Actions, and use managed identity.
