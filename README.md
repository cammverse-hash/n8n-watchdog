# n8n Heartbeat + Output Watchdog

One n8n workflow that watches your other workflows and alerts you when:

- a workflow **has not run** inside its expected window (dead trigger, deactivated workflow),
- its last run **did not succeed**, or
- its last run was **green but a step you choose produced too few items**, for example an API quietly returning an empty list.

You do not edit the workflows it watches. It reads their last execution through the n8n API.

## Example alert

```
n8n watchdog:
- Lead sync: 'Fetch leads' produced 0 items (minimum 1) though the run was green
- Never runs: no runs found at all
```

This is the actual output from the local test run (n8n 2.47.7, self-hosted).

## Setup (about 5 minutes)

1. **Import** `heartbeat-output-watchdog.json` into n8n (Workflows > Import from file).
2. **Create an API key** in n8n: Settings > n8n API.
3. **Create a credential:** type *Header Auth*, name `X-N8N-API-KEY`, value = your API key. Select it in the **Get last run** node.
4. **Edit the Config node** (the only node you need to change):

   ```js
   const n8nUrl = 'http://localhost:5678';           // your instance, no trailing slash
   const alertWebhookUrl = 'https://hooks.slack.com/services/...'; // Slack or Discord webhook
   const watch = [
     { workflowId: 'abc123', label: 'Lead sync', maxQuietMinutes: 60, countNode: 'Fetch leads', minItems: 1 },
     { workflowId: 'def456', label: 'Daily report', maxQuietMinutes: 1500, countNode: '', minItems: 0 },
   ];
   ```

   | Field | Meaning |
   |---|---|
   | `workflowId` | From the workflow's URL |
   | `label` | Name shown in the alert |
   | `maxQuietMinutes` | Alert if the last run is older than this |
   | `countNode` | Exact name of the node that must produce items; `''` to skip the count check |
   | `minItems` | Alert if that node produced fewer items than this |

5. **Activate** the workflow. It runs every 15 minutes and stays silent while everything is fine.

The **Send alert** node posts `{ text, content }`, which works for Slack (`text`) and Discord (`content`). Swap it for an Email or Telegram node if you prefer.

## Limits (read these)

- **It runs inside the n8n instance it watches.** If the whole instance is down, it cannot alert you. Add an external uptime check on your instance's `/healthz` URL with a free monitor, so the alert comes from outside n8n.
- **It needs successful executions to be saved.** If you set `EXECUTIONS_DATA_SAVE_ON_SUCCESS=none`, or prune executions aggressively, it sees no recent runs and will report the workflow as quiet.
- **It checks only the latest run** of each workflow, not every run in between.
- **Quiet days:** if zero items is sometimes normal (no orders on Sunday), set `minItems: 0` for that workflow, or leave `countNode` empty.
- **Tested on:** self-hosted n8n 2.47.7. It has not been tested on n8n Cloud.

## How it was tested

A sample "lead sync" workflow was run with 3 items, then with 0 items. A second workflow never ran.

| Case | Result |
|---|---|
| Healthy run with 3 items | Not flagged |
| Green run with 0 items | Flagged |
| Workflow that never ran | Flagged |

## Licence

MIT. Use it, change it, and use it in client work.

## Client handover kit (paid, early access)

Building n8n workflows for clients? The Client-Ready n8n Watchdog Kit adds a weekly client health report, a handover checklist, an incident template and an outside-n8n alarm setup. Early access $19, delivered by 13 Dec 2026, full refund if not delivered: https://clearfernstudio.gumroad.com/l/n8n-watchdog
