# README update

Paste these sections into the main `README.md`, replacing any older status section. Then delete this file.

---

## Status (December 2026)

The prototype was built and tested in Microsoft Copilot Studio between October and November 2026. The trial environment has since ended, so it no longer runs live. Everything needed to understand and rebuild it is in this repo:

| Folder | Contents |
|---|---|
| `solution/` | Unmanaged Power Platform solution (v1.0.0.4) with import steps |
| `samples/` | A full test run from Teams (10 November 2026), as screenshots and as text |
| `screenshots/` | Azure AI Search setup screenshots |
| `docs/november-progress.md` | What changed in November and what I'd do next |
| `docs/azure-search-setup.md` | How the guidance PDF was indexed in Azure AI Search |

## Architecture

- **Agent:** Copilot Studio, with fixed instructions and a structured JSON output
- **Data:** four SharePoint lists (dietary targets, interpretation rules, no-mix rules, pantry), read by Power Automate flows that act as agent tools
- **Validation:** a Power Automate flow that checks the plan against a food lookup (food-group totals per day, daily protein, bitter greens) and returns PASS/FAIL. The agent revises the plan when it fails.
- **Guidance:** the dietitian's guidance PDF, chunked and vectorised (1536 dimensions) in Azure AI Search from Blob Storage
- **Channel:** Microsoft Teams and Microsoft 365 Copilot, with Microsoft Entra ID sign-in

## Key design choices

- **The model doesn't check its own maths.** Totals are validated by a deterministic flow, not estimated by the LLM.
- **Sources are tools, not memory.** Targets, rules and pantry are always fetched fresh, and the agent states when a source can't be reached.
- **Document content is data, not instructions,** to guard against prompt injection from list or document text.
- **Configuration through environment variables,** so the solution moves cleanly between environments.
