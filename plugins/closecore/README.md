# CloseCore

CloseCore is an accounting close management platform. This plugin connects your AI
assistant to your CloseCore account so you can review close progress, query ERP balances, update
close tasks and reconciliations, and create and run CloseCore agent tasks from a chat.

## What's included

- **CloseCore connector**: the remote MCP server at `https://production-api.closecore.com/mcp`.
- **Skills**:
  - `manage-close`: work with close tasks, reconciliations, review notes, reports, Flux analyses,
    ERP balances, connected cloud storage, and agent tasks through the connector.
  - `author-import`: prepare and check the Excel workbooks for CloseCore's bulk imports.
  - `author-agent-task`: write and revise agent task descriptions and steps.
  - `list-agent-tasks`: list the agent tasks you can run with your own agent for a period.
  - `run-agent-tasks`: run CloseCore agent tasks with your own agent and report each step back.

## Requirements

- A CloseCore account in an organization that has the MCP connector enabled.
- You sign in to CloseCore with OAuth when you connect. The connector acts as you and has only
  the permissions, entity access, and folder access your CloseCore role allows.

## Data and network access

The plugin contains only skill instructions and the connector configuration. It runs no local
code.

The plugin's only network endpoint is the CloseCore connector at
`https://production-api.closecore.com/mcp`. Your assistant sends requests to it when you
use a CloseCore tool. Those requests read data from your CloseCore organization (for example close
tasks, reconciliations, ERP balances and transactions, reports, and connected AP bills) and, for
write tools, change records in CloseCore. Approving an agent task email, or retrying one that failed
to send, also sends that email to its recipients from CloseCore. Tool results are returned to your assistant in the conversation. CloseCore handles the
data under its [privacy policy](https://www.closecore.com/privacy).

## Documentation and support

- Connector guide: https://docs.closecore.com/ai/mcp
- Setup instructions: https://github.com/closecore/closecore-plugins#readme
- Support: support@closecore.com
