# November 2026 progress

> Draft summary. Check each item against your own notes before pushing, and add the full DEC-46+ entries from your decision log if you have them.

## Summary

Between 30 October and 12 November the prototype moved from prompts and test files to a packaged, deployed agent:

- **Packaged as a custom solution.** The agent, its five flows and its environment variables now live in one unmanaged solution (`solution/MealPlanner_1_0_0_4_unmanaged.zip`), so it can be moved between environments.
- **Environment variables for data sources.** The SharePoint site and the four lists (dietary targets, interpretation rules, no-mix rules, pantry) are set through environment variables, not hard-coded.
- **Enforced validation (DEC-47).** Plan checking is done by a Power Automate flow, not the model's own arithmetic. The agent must output a fixed JSON plan, the flow validates it against a food lookup, and the agent revises the plan if it fails.
- **Model switched to GPT-6 Astra (DEC-48, 5 November).** On prompt v9, GPT-6 Astra reported the flow's result honestly in 3 of 3 runs, including an honest FAIL by 0.3 g of protein. GPT-5 Chat did so in 4 of 7 and fabricated a PASS twice. The sample is small, so every run from then on records its model.
- **Protein visibility gap (not fixed).** The flow checks daily protein (70–80 g), but only reports it in `issues` on a FAIL. On a PASS no protein numbers are returned, so the agent cannot confirm the target was checked. Both models flagged this. The planned fix (return each day's protein total) was not made before the trial ended.
- **Teams with Entra sign-in.** Published to Microsoft Teams and Microsoft 365 Copilot, with users signing in through Microsoft Entra ID.
- **Azure AI Search for dietitian guidance (DEC-50).** The guidance document is indexed in Azure AI Search, so the agent can answer from the dietitian's guidance rather than relying on file upload.

## Status at close (December 2026)

- The Microsoft 365 and Copilot Studio trials have ended, so the agent can no longer be run live.
- Azure resources were deleted to stop costs.
- The solution export, a sample run and these notes are kept here as the record of the working prototype.

## What I'd do next

- Return each day's protein total from the validation flow.
- Move validation into a tested Python function, with unit tests and CI.
- Compare a smaller model against the current one using the golden set.
- Define the infrastructure as code (Bicep) and deploy with GitHub Actions.
