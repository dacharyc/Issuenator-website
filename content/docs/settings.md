---
title: "Settings"
weight: 40
description: "Configure Issuenator to match your workflow"
date: 2026-01-01
---

Access Settings via **Cmd+,** or from the application menu.

## Global Settings

### Default Dashboard

Choose which dashboard opens when you launch Issuenator: Inbox, Watching, My Issues, or Assigned. A change takes effect the next time you open the app.

### Inactive Threshold

Number of days without activity before an issue moves to the Inactive dashboard. Issues automatically return when they receive new activity.

**Default:** 30 days

### Archive Timing

How long after an issue closes before it moves to Archived. Different dashboards have different default behaviors:

| Dashboard | Default Behavior |
|-----------|-----------------|
| My Issues | Archive only on acknowledgment |
| Watching | Configurable delay |
| Assigned | Configurable delay |
| Inbox | Configurable delay after closure |
| Ignored | Immediately on closure |

### Fetch Frequency

How often Issuenator automatically fetches new issues from GitHub.

| Option | Description |
|--------|-------------|
| Several times per hour | Most frequent updates |
| **Hourly** (default) | Balanced freshness and API usage |
| Several times per day | Reduced API calls |
| Daily | Minimal API usage |

### Display Options

- **Labels to show** and **Tags to show**: the most labels and tags an issue card shows before the rest are folded into a "+N" indicator. Both default to 3.
- **Collapse viewed comments**: when on (the default), comments you've already seen start collapsed in the issue detail view, so you land on what's new. You can still expand them for the issue you're reading.

### Accessibility

- **Show text for issue state**: writes "Open" or "Closed" beside the state icon on each issue card.
- **Show text for PR state**: writes "Open", "Merged", or "Closed" beside the state icon of a linked pull request in the issue detail view.

Both are off by default. Turn them on if the icons or their colors are hard to tell apart.

### Agent Server

Choose whether to enable the Agent Server, and if yes, what permissions it should have.

- Enable or disable the server (disabled by default)
- Specify a port
- Check server status
- Permit agent writes (otherwise agents can only read or trigger issue fetch)
- Change approval timeout
- Choose whether agents ask for your approval in their own client, or always wait for you in Agent Actions
- Regenerate the authentication token
- Choose your agent and copy the command that registers the server with it
- Test the connection to the server

You can open these settings directly from **Agents → Agent Server Settings**. See [Agent Server](../agent-server/) for details.

## Per-Repository Settings

Override global settings for individual repositories:

### Custom Name & Color

Give repositories display names and colors for visual recognition in the issue list.

### Archive Override

Set a custom archive delay for this repository's issues.

### Inactive Override

Set a custom inactive threshold for this repository.

### Fetch Frequency Override

Fetch this repository more or less frequently than the global default.

### Labels

Mark a label as **Priority** to always show it first on issue cards, or **Hidden** to keep it off the cards. You can also set these from the context menu on any label.

## API Key Management

### Viewing Token Status

See when your token expires (if expiration was set).

### Updating Your Token

1. Choose **Issuenator → Manage API Key** (Cmd+K)
2. Enter your new token
3. Click Save

The new token is validated before saving. Your old token is replaced in Keychain.

## Keyboard Shortcuts

### Navigation

| Shortcut | Action |
|----------|--------|
| Cmd+1 | Go to Inbox |
| Cmd+2 | Go to Watching |
| Cmd+3 | Go to My Issues |
| Cmd+4 | Go to Assigned |
| Cmd+5 | Go to Inactive |
| Cmd+6 | Go to Ignored |
| Cmd+7 | Go to Tagged |
| Cmd+8 | Go to Archived |
| Cmd+F | Focus Search |

### Issues

| Shortcut | Action |
|----------|--------|
| Cmd+B | Toggle Bulk Operations |
| T | Apply Tags to Selected Issue |
| Cmd+Ctrl+W | Watch an Issue by URL |

### Repositories

| Shortcut | Action |
|----------|--------|
| Cmd+Ctrl+A | Add Repository |
| Cmd+Ctrl+M | Manage Repositories |

### Tags

| Shortcut | Action |
|----------|--------|
| Cmd+Ctrl+T | Create Tag |
| Cmd+Ctrl+G | Manage Tags |

### Filters

| Shortcut | Action |
|----------|--------|
| Ctrl+F | Create Filter |
| Ctrl+M | Manage Filters |

### Agents

| Shortcut | Action |
|----------|--------|
| Cmd+Shift+A | Agent Actions |

### App

| Shortcut | Action |
|----------|--------|
| Cmd+, | Open Settings |
| Cmd+K | Manage API Key |
| Cmd+L | View Logs |
| Cmd+D | View Documentation |

## Activity Logs

Issuenator keeps a log of app activity during each session, which can be useful for troubleshooting or understanding what happened during a fetch.

**Viewing Logs**
- Press Cmd+L or choose Help → View Logs
- Logs show fetch operations, errors, and app events
- Logs are kept in memory only and cleared when you quit the app
- You can export logs to a file for support requests
- If you have the Agent Server enabled, you can also filter log activity to see `Agent` activity

**Agent Actions**

If the Agent Server is enabled, you can review the activities your agent has performed and answer its requests.

- Press Cmd+Shift+A or choose Agents → Agent Actions
- Choose whether to Accept or Revert changes, or Approve or Deny proposed destructive actions
- Export actions as a CSV if you need to keep a record for compliance
