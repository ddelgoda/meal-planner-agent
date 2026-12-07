# Solution export

`MealPlanner_1_0_0_4_unmanaged.zip` is the unmanaged Power Platform solution for the Meal Planner agent (version 1.0.0.4, publisher: Dilini Delgoda). It can be imported into another environment and edited.

## What's inside

**Agent (Copilot Studio)**
- Meal Planner agent, published to Microsoft Teams and Microsoft 365 Copilot
- System instructions covering sources, planning rules, conflict handling, data safety and a fixed output format ending in a `{"plan":[...]}` JSON block

**Agent tools (Power Automate flows)**

| Tool | What it does |
|---|---|
| Get dietary targets | Reads the dietary targets SharePoint list and returns it to the agent |
| Get interpretation rules | Reads the user's clarifications of the targets and no-mix rules |
| Get no-mix rules | Reads the no-mix rules list |
| Get pantry | Reads the current pantry list |
| Validate plan totals | Takes the plan JSON, looks up each ingredient's food group, sums grams per group per day, checks daily protein (70–80 g, reported only on a FAIL) and checks for at least 2 bitter-green meals. Returns PASS/FAIL with notes |

**Environment variables**
- `mp_SharePointsite`: the SharePoint site holding the lists
- `mp_Dietarytargetslist`, `mp_Interpretationruleslist`, `mp_Nomixruleslist`, `mp_Pantrylist`: the lists

No keys or secrets are stored in the export. Connections are set up again on import.

## Importing

1. In [make.powerapps.com](https://make.powerapps.com), select the target environment.
2. Go to **Solutions** and choose **Import solution**, then select the zip.
3. Create or select a SharePoint connection when prompted.
4. Set the environment variables to your own SharePoint site and lists.
5. Open the agent in Copilot Studio and publish it.
