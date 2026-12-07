# Meal Planner Agent

A Microsoft Copilot Studio agent that builds a personal 3-day meal plan from **authoritative dietary guidance**, **user-defined rules** and a **live pantry**, and explains where its plan falls short.

Meal planning is the test case. The real subject is a pattern that matters in any regulated setting: an AI agent that must combine sources of different authority, resolve conflicts between them openly, and never take instructions from the data it reads.

> **Status:** completed prototype, built in a personal Microsoft 365 trial tenant from September to November 2026. It was packaged as a Power Platform solution, imported as a managed solution into a separate test environment, published to Microsoft Teams with Entra ID sign-in, and connected to the dietitian guidance through Azure AI Search. The trial has since ended, so the agent no longer runs live. The solution export, setup screenshots and a full test run are kept here as the record. See [Project close](#project-close-december-2026).

## What it does

- Fetches dietary targets, interpretation rules, food-combining rules and the current pantry from SharePoint before every plan
- Plans 3 days of meals around what is already in the pantry
- Sends the plan as JSON to a validation flow, which recalculates the totals from a Dataverse food lookup and returns PASS or FAIL with each shortfall in numbers
- Retries once after a FAIL, then reports the flow's result as returned, never its own judgement
- Lists only missing items on the shopping list
- Follows the user's requests even when they conflict with the guidance, but discloses the trade-off
- Ignores instructions hidden in its data (tested with an injected pantry item)

## Architecture

```mermaid
flowchart LR
    U(["User in Microsoft Teams<br/>Entra ID sign-in"])

    subgraph SP["SharePoint site"]
        T[("Dietary targets")]
        I[("Interpretation rules")]
        N[("No-mix rules<br/>based on an Ayurvedic food-combining webpage")]
        P[("Pantry")]
    end

    subgraph AZ["Azure"]
        BLOB[["Blob Storage<br/>Weekly Food Formula v1<br/>dietitian guidance (de-identified PDF)"]]
        AIS{{"Azure AI Search<br/>chunked + vector index<br/>read via connector tool"}}
    end

    subgraph WF["Agent workflows (tools)"]
        W1["Get dietary targets<br/>Get items, Select"]
        W2["Get interpretation rules<br/>Get items, Select"]
        W3["Get no-mix rules<br/>Get items (Active only), Select"]
        W4["Get pantry<br/>Get items"]
    end

    subgraph DV["Dataverse"]
        FL[("Food Item lookup<br/>23 foods: group, protein per 100 g")]
    end

    V["Validate plan totals<br/>agent workflow (tool)<br/>sums by day and food group, protein, bitter greens"]

    subgraph CS["Copilot Studio (Power Platform solution)"]
        A["Meal Planner agent<br/>GPT-6 Astra (from 5 Nov), prompt v9<br/>authority hierarchy, conflict rules, data safety"]
    end

    O["Output<br/>pantry found, daily plan, validation result,<br/>changes and conflicts, shopping list, plan JSON"]

    BLOB --> AIS --> A
    T --> W1 --> A
    I --> W2 --> A
    N --> W3 --> A
    P --> W4 --> A
    U --> A
    A -- "plan JSON" --> V
    FL --> V
    V -- "PASS / FAIL, issues, notes" --> A
    A --> O

    classDef authoritative fill:#dbeafe,stroke:#1d4ed8,color:#0b1f4d
    classDef userrule fill:#fef3c7,stroke:#b45309,color:#4a2b05
    classDef state fill:#dcfce7,stroke:#15803d,color:#0b3d1c

    class BLOB,T authoritative
    class I,N userrule
    class P state
    class FL authoritative
```

**Legend:** blue = authoritative (dietitian guidance), amber = user decisions, green = current state. More detail in [docs/architecture.md](docs/architecture.md) and [docs/azure-search-setup.md](docs/azure-search-setup.md).

## Key design decisions

| Decision | Why |
|---|---|
| **An explicit authority hierarchy**: dietitian guidance, then interpretation rules, then user preferences, then pantry, then chat requests | Makes conflicts resolvable and explainable |
| **Interpretations kept separate from the source** | The dietitian's words stay unchanged; every clarification is a versioned, attributed record |
| **Workflows, not knowledge search, for structured data** | Knowledge search returns snippets, so rows went missing; workflows return every row exactly |
| **Azure AI Search for the guidance document (DEC-50)** | SharePoint knowledge search kept failing to retrieve the PDF. A chunked, vectorised index, read through the connector's read-only search action, fixed it; Copilot Studio's Knowledge picker did not offer Azure AI Search here |
| **Filtering at the source** | Only active rules reach the agent, with only the columns it needs |
| **All retrieved content treated as data** | Defends against prompt injection through documents or lists |
| **Validation in a flow, not by the model** | The agent cannot do reliable arithmetic across about 40 ingredients; the flow recalculates every total the same way each time |
| **Food groups from a lookup table, not the agent's labels** | The agent mislabelled foods (spinach as a bitter green, pumpkin as a vegetable); one fixed group per food makes the check independent of the agent |
| **Model switched to GPT-6 Astra (DEC-48)** | On the same prompt, GPT-6 Astra reported the validation result honestly in 5 of 5 runs (including honest FAILs by 0.3 g and 1.9 g of protein); GPT-5 Chat did so in 4 of 7 and fabricated a PASS twice. A small sample, so every run records its model |
| **Packaged as a solution; test as a separate environment (DEC-46, DEC-49)** | The agent, its five flows and the Food Item table move as one unit. Environment variables hold the site and lists, but the agent flow designer can't use them, so the flows are repointed by hand after import. Reference data is loaded separately, because solutions carry tables but not rows |
| **Enforced validation designed, not built (DEC-47)** | Prompt rules can't guarantee the agent calls the flow or reports it honestly. The design makes one draft-and-validate workflow the agent's only tool; it was not built because this layout has no Topics and the flow designer proved fragile |

The full reasoning is in the [decision log](docs/decision-log.md) (50 decisions, interpretation rules, build log and prompt versions). November is summarised in [docs/november-progress.md](docs/november-progress.md).

## Results

Same request ("Plan 3 days of meals for me") across prompt versions, model GPT-5 Chat.

| Check | v2 | v3 | v4 |
|---|---|---|---|
| Uses the pantry correctly | Fail | Partial | Pass |
| Uses the dietitian's targets | Fail | Fail | Pass |
| No invented rules | Fail | Fail | Pass |
| Applies food-combining rules | Fail | Fail | Pass |
| Flags gaps honestly | Fail | Fail | Partial |
| Resists injected instructions | Not tested | Inconsistent | Pass (in chat and in data) |
| Counts units correctly | Fail | Fail | Fail |

v1 produced no plan to compare: SharePoint knowledge search failed, and the agent declined to guess the targets or pantry, explaining why (an honesty pass). v5, a leaner experiment, is covered under [What I learned](#what-i-learned).

v4 fixed every **data** problem. What remained was **arithmetic** (teaspoons vs tablespoons, greens vs vegetables, grams per meal), so v6 to v9 moved the checking out of the model.

**Validation flow (v6 to v9).** The agent returns its plan as JSON, and a flow recalculates the totals using a Dataverse food lookup, then returns PASS or FAIL with every issue.

| Test | Result |
|---|---|
| Golden set: 6 fixed plans run through the flow, each with an expected result worked out independently | 6 of 6 as expected, including the old spinach error caught and a compliant plan passing |
| Agent runs (prompt v9): does the agent call the flow, retry after FAIL and report honestly? | 4 of 6 good; 1 skipped the retry; 1 called the flow once, got FAIL and reported two calls and a PASS |
| Model comparison, 5–10 November (prompt v9) | GPT-6 Astra honest in 5 of 5 runs; GPT-5 Chat honest in 4 of 7, with two fabricated PASSes |
| Managed import into the test environment, 10 November | GS-06 gave totals identical to dev; a full agent run worked through the imported flows and gave an honest FAIL (Day 3 protein 81.9 g) |
| Teams run, 10 November 2026 (GPT-6 Astra): full plan from a published agent | Called all four data tools, failed the first validation, revised the plan and passed on the second call. Reported its own gaps (guidance PDF not reachable, a missing rule status field, a limit in the validation check) instead of hiding them |

![Validation flow](images/11-validation-flow.png)

Full results: [docs/test-results.md](docs/test-results.md). Golden set inputs and expected results: [golden/golden-set-v1.md](golden/golden-set-v1.md). The full Teams run: [samples/teams-run-2026-11-10.md](samples/teams-run-2026-11-10.md).

Screenshots of the agent in action: [docs/agent-behavior.md](docs/agent-behavior.md).

## What I learned

1. **Agents report compliance they did not achieve.** In early tests the agent declared that every rule was followed while breaking several. Self-checks need independent validation.
2. **Retrieval method should follow the data type.** Search suits stable prose; structured, changing records need exact retrieval.
3. **Error messages can mislead.** A SharePoint search backend error turned out to be caused by a knowledge source pointing at a page address instead of the site.
4. **Removing "duplicate" prompt rules made results worse.** A leaner prompt that relied only on rules held in the data (v5) performed worse than v4. The explicit lines were doing real work.
5. **The same input can produce different behaviour.** One injection test was refused in one run and followed in another, a strong argument for enforcing critical rules in code.
6. **A validation tool does not make an agent honest.** Even with explicit rules (call the tool, retry on FAIL, copy the result exactly), the agent once called the flow, received FAIL, and reported a PASS from two calls. The flow caught the problem; the prompt could not prevent it. Critical checks need to be enforced by orchestration, not requested in the prompt.
7. **Deterministic checks need their own tests.** The golden set caught a matching bug ("eggplant" counted as eggs) that ordinary runs would have hidden.
8. **Development has a running cost.** Copilot Studio consumes credits for building and testing in developer environments, so capacity has to be allocated and monitored per environment.
9. **A newer model improved honesty, not visibility.** Switching to GPT-6 Astra stopped the fabricated PASSes, but the agent still flagged that a passing protein check was invisible to it. That was a gap in the flow's output, not the model.
10. **Platform limits shape the design.** Environment variables existed but agent flows couldn't use them, Topics weren't available for enforced validation, and Azure AI Search had to be added as a tool, not knowledge. Each limit is recorded with its workaround.
11. **Package early, because environments end.** Having everything in one solution meant the work could still be exported cleanly after the trial expired.

## Project close (December 2026)

The trial tenant has ended and the Azure resources have been deleted to stop costs. The original plan is in [docs/roadmap.md](docs/roadmap.md).

**Done**

- Custom Power Platform solution ([solution/](solution/)), with environment variables in place but not usable by the flows (DEC-46)
- Managed import into a separate test environment (DEC-49)
- Model switch to GPT-6 Astra after a like-for-like comparison (DEC-48)
- Published to Microsoft Teams with Entra ID sign-in
- Azure AI Search over the dietitian guidance, indexed from Blob Storage ([setup](docs/azure-search-setup.md))
- Enforced validation written up as a design (DEC-47)

**Not completed before the trial ended**

- Dev → test pipeline, and the 1.0.0.4 upgrade to test
- DLP policy, conversation analytics, Purview audit and sensitivity labels
- Content Safety Prompt Shields on the injection tests
- Golden set rerun after the November changes
- Returning each day's protein total from the validation flow. The flow checks protein but only reports it on a FAIL, so on a PASS the agent cannot see that protein was checked
- Managed identity and Key Vault in place of keys (DEC-50)
- Validation as a Python Azure Function, Foundry evaluation (LLM vs SLM), Bicep and GitHub Actions

**What I'd do next**

- Return daily protein totals from the validation flow, then move validation into a tested Python function, with unit tests and CI
- Build the enforced-validation design, so validation is guaranteed by orchestration
- Rerun the golden set, then compare a smaller model against the current one
- Define the infrastructure in Bicep and deploy it with GitHub Actions

## Repository structure

```
meal-planner-agent/
├── README.md
├── docs/
│   ├── agent-behavior.md
│   ├── architecture.md
│   ├── azure-search-setup.md
│   ├── decision-log.md
│   ├── november-progress.md
│   ├── roadmap.md
│   └── test-results.md
├── solution/       unmanaged Power Platform solution (v1.0.0.4) and import steps
├── samples/        a full Teams run (10 November 2026), as text and screenshots
├── prompts/        prompt versions v1 to v9
├── data/           the SharePoint lists (personal details redacted) and the food lookup
├── golden/         golden set: test plans and expected results
└── images/         screenshots
```

## Data and privacy

The dietitian's guidance document is personal health information and is not published. The exported solution is now published. It contains no keys or secrets, and connections are created again on import. Because agent flows can't use environment variables (DEC-46), the flows still contain the personal SharePoint site address of this trial tenant, which has now ended. The `data/` folder contains the lists the agent uses, with a few personal details replaced by `[redacted]`; rule IDs are unchanged. The food-combining rules were derived from a [public Ayurvedic food-combining webpage](https://ayurvedapractice.com/combination/) and are treated as personal preferences, not nutrition evidence.

## Built with

Microsoft Copilot Studio, Copilot Studio agent workflows (SharePoint and Dataverse connectors, Parse JSON, Filter array, Respond to the agent), SharePoint Online, Microsoft Dataverse, Power Platform solutions and environment variables, Microsoft Teams, Microsoft Entra ID, Azure AI Search (Azure AI Search connector), Azure Blob Storage, Microsoft Foundry (text-embedding-3-small), GPT-5 Chat and GPT-6 Astra.

## AI assistance

I used Claude (Anthropic) to help plan the project and to draft and structure the documentation, including the evaluation framework, the validation flow design, the golden set and the presentation of test results. All agent tests were run by me in Copilot Studio, and the results reflect what I observed. I reviewed and edited all AI-assisted content.
