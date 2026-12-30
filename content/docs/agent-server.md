---
title: "Agent Server and MCP Access"
weight: 45
description: "Issuenator lets you collaborate with your favorite agents"
date: 2026-11-08
---

Issuenator provides an optional **Agent Server** you can enable to let your favorite agent perform actions in Issuenator through MCP. This setting is disabled by default; when you enable it, Issuenator runs a local server that enables MCP access.

## What your agent can do

The Agent Server is designed to let your agent help you manage issues, including:

- Summarize new activity for you
- Plan work based on tags related to issue priority or other details that only exist locally in Issuenator, not in GitHub
- Triage incoming requests on your behalf by applying tags, proposing filters, and clearing notifications
- Manage the repositories and issues you watch through Issuenator

The agent works through MCP tools that enable it to access things you can also do in the UI, such as:

- List issues, including seeing custom tags you've applied or whether you've seen updates
- Add and remove repositories
- Create filters
- Mark inbox items and updates as viewed
- Create and apply tags
- Archive and delete issues

Everything an agent does gets a UI indicator so you can keep an eye on what agents are doing, and decide whether to accept or revert agent changes. For example:

- Agent-proposed filters get an `Agent` label next to the name in the Manage Filters UI
- Issues where agents have taken some action get a new `Agent Activity` section that summarizes the actions an agent has done
- You can access an Agent Actions UI that aggregates all pending, approved, and reverted actions an agent has taken in the app, so you can bulk accept or revert or see a history of what the agent has done
- Agent activities appear in the app log as a filterable drop-down, and there is a separate agent actions log you can view and export if you need it for compliance activities

### Performing destructive actions

The Agent Server holds destructive actions for your approval.

In the Issuenator UI, you can view pending destructive actions in **Agent Actions** and approve or decline them.

If your agent harness supports it, Issuenator also uses an MCP protocol feature called elicitation to have the harness client ask for human approval when taking destructive actions. This shows up as a dialog in your terminal or GUI asking you to approve or deny the action the agent has proposed.

How this looks depends on the agent:

| Agent | Where it asks |
|-------|---------------|
| Claude Code | In the terminal |
| Codex CLI | In the terminal |
| GitHub Copilot CLI | In the terminal |
| GitHub Copilot in VS Code | In the chat |
| Antigravity | In a dialog that doesn't show what you're approving |
| Pi | It doesn't ask. Requests wait in **Agent Actions** |

If you'd rather review every request in Issuenator, turn off **Ask for approval in the agent's client** in the Agent Server settings. Every request then waits in **Agent Actions**. This is the better choice for Antigravity, whose dialog doesn't say what it's asking, and for agents you run unattended, which may answer a prompt themselves.

Most destructive actions can be reverted, but a few of them can't, including:

- Removing a repository from Issuenator; once a repository is removed, all of its watched issues and Issuenator history is also removed
- Ignoring an issue in a repository you're not watching; once you ignore it, it is removed from Issuenator
- Clearing archived issues; once archived issues are deleted, no history is retained in Issuenator

The Agent Server takes extra care around these activities, which is why we request human approval when an agent attempts to perform them. However, this extra approval step is only available in harnesses that support MCP elicitation.

The full list of destructive actions that Issuenator holds pending approval includes:

- Issues
  - Mark viewed
  - Ignore
  - Archive
  - Delete
- Repositories
  - Remove repositories

### Approve or Revert Agent Actions

Issuenator provides several ways to approve or revert agent writes:

#### Issues

In any issue where an agent has taken actions, you'll see an `Agent Activity` section. Use the buttons to Accept or Revert the actions listed there.

#### Filters

In the **Filters** -> **Manage Filters** view, you can see a list of all filters. Any filter proposed by an agent gets an `Agent` label, and is paused by default. Review the proposed filters, and press the `Play` icon to apply a proposed filter. Alternately, you can edit the filter before applying it, or delete the filter.

#### Review Agent Actions

There are two ways to access the **Agent Actions** UI where you can see details about all agent activity:

1. Expand `More` in the app's main sidebar and select **Agent Actions**.
2. Go to the **Agents** menu, and select **Agent Actions** (Cmd+Shift+A).

{{< screenshot name="agent-actions" alt="The Agent Actions window. At the top, under Waiting for your approval, an agent's request to archive two issues has Decline and Approve buttons. Below, under Awaiting your review, three changes the agent made each have Accept and Revert buttons." caption="Agent Actions, with a request waiting for approval above the changes awaiting review." >}}

The Agent Actions UI provides three lists:

- Pending destructive actions that are waiting your approval
- A summary of applied changes for your review, which you can choose to accept or revert
- A history of activity and your choices about reviewed and pending activity

## Enable the Agent Server

To enable the Agent Server:

1. Go to the **Agents** menu and select **Agent Server Settings**. You can also open **Settings** from the **Issuenator** menu and select **Agent Server** in the sidebar.
2. Optional: you can change the proposed port, if the default port is busy on your machine.
2. Toggle the "Enable agent server" to on.
3. Optional: toggle "Allow agent writes" to let an agent perform actions on your behalf. Without this toggle enabled, the agent can still list issues and get incoming details through read-only Issuenator tools, but cannot make any changes to your local data.

The Agent Server only runs when the Issuenator app is open. 

## Connect your agent

The first time you enable the Agent Server, you must register the MCP tools with your preferred agent.

Whenever you close the Issuenator app, the MCP tools disconnect and you may need to reconnect them when you open the app again.

### Add the MCP server

When you enable the Agent Server, the Issuenator app writes the authentication token to your macOS Keychain.

Issuenator supplies a registration command for each agent it has been tested with:

- Claude Code
- Codex CLI
- GitHub Copilot CLI (GitHub Copilot in VS Code uses the same registration)
- Antigravity
- Pi

To get the command for your agent:

1. Go to the **Agents** menu and select **Agent Server Settings**.
2. Under **Register an Agent**, choose your agent from the **Agent** menu.
3. Press the copy button beside the command.
4. Paste the command into your terminal and run it.

The command already has the port your Agent Server is running on. It doesn't contain the token: it reads the token from your Keychain when it runs, so macOS may ask once to allow that.

Run register commands from your terminal, not a running agent session. Pasting the command risks your agent deciding to run it, which can write the authentication token into the agent session and send it to your agent provider's API. This exposes your authentication token; if you paste it into your agent session, you should use the `Regenerate Token` button to rotate the token.

To use an agent that isn't in the list, follow that agent's own MCP setup. It needs two things: the URL `http://127.0.0.1:<PORT>/mcp`, and an `Authorization: Bearer` header carrying the token.

The commands below are the same ones Settings gives you, shown here for reference. Replace `<PORT>` with the port where your Agent Server is running.

#### Claude Code

```bash
claude mcp add --transport http issuenator http://127.0.0.1:<PORT>/mcp --header "Authorization: Bearer $(security find-generic-password -s Issuenator-agent-token -a mcp -w)"
```

Claude Code registers the server for the project you run the command in. Use `cd` to enter the project directory first, and run the command again in each project where you want the tools.

If you want the Issuenator MCP tools to be available in a Claude Code session you start from anywhere on your filesystem, add `--scope user` to the end of the command.

After you register the server, type `/mcp` into a Claude Code session and select `issuenator` from the MCP servers listed there.

#### Codex CLI

```bash
export ISSUENATOR_TOKEN="$(security find-generic-password -s Issuenator-agent-token -a mcp -w)"
codex mcp add issuenator --url http://127.0.0.1:<PORT>/mcp --bearer-token-env-var ISSUENATOR_TOKEN
```

Codex doesn't store the token. It reads it from the `ISSUENATOR_TOKEN` variable each time it starts, so start Codex from the same terminal window. In a new window, run the first line again, or add that line to your shell profile.

#### GitHub Copilot CLI

```bash
copilot mcp add --transport http issuenator http://127.0.0.1:<PORT>/mcp --header "Authorization: Bearer $(security find-generic-password -s Issuenator-agent-token -a mcp -w)"
```

GitHub Copilot in VS Code reads the same registration, so this covers both.

#### Antigravity

```bash
agy mcp add --header "Authorization: Bearer $(security find-generic-password -s Issuenator-agent-token -a mcp -w)" issuenator http://127.0.0.1:<PORT>/mcp
```

Sign in first with `agy login`. Antigravity's approval dialog doesn't show what it's asking you to approve, so consider turning off **Ask for approval in the agent's client** and answering in **Agent Actions** instead.

#### Pi

```bash
export ISSUENATOR_TOKEN="$(security find-generic-password -s Issuenator-agent-token -a mcp -w)"
pi mcp add issuenator --url http://127.0.0.1:<PORT>/mcp --bearer-token-env-var ISSUENATOR_TOKEN --exposure direct
```

Like Codex, Pi reads the token from the `ISSUENATOR_TOKEN` variable each time it starts, so start it from the same terminal window, or add the first line to your shell profile. Pi never asks for approval itself: requests that need it wait in **Agent Actions**.

### Reconnect after closing the app

The Agent Server only runs when the Issuenator app is running. Harnesses may see the MCP server tools as disconnected when you close the app, and you may need to reconnect again after you re-open the Issuenator app.

In Claude Code, type `/mcp` into the Claude session and select `issuenator` from the MCP servers listed there.

## Rotate an Agent Server token

If you have pasted your agent server token into your agent's running session, or if you rotate tokens regularly, you can generate a new token for the Issuenator MCP server.

To rotate an Issuenator Agent Server token:

1. Go to the **Agents** menu and select **Agent Server Settings**.
2. Press the `Regenerate Token` button.
3. Register each agent again, because every registration made with the old token stops working:
   - Claude Code, GitHub Copilot CLI, and Antigravity keep a copy of the token. Remove the MCP server from the agent (in Claude Code, `claude mcp remove issuenator`), then add it again with the command from Settings.
   - Codex CLI and Pi read the token from `ISSUENATOR_TOKEN`. Run the `export` line again, and restart the agent from that terminal window.
4. Reconnect the MCP tools from your running agent session. In Claude Code, type `/mcp` into the Claude session and select `issuenator` from the MCP servers listed there.
