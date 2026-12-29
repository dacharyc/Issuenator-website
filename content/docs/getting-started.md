---
title: "Getting Started"
weight: 10
description: "Install Issuenator and start tracking issues"
date: 2026-01-01
---

## Installation

Download Issuenator from the [Mac App Store](#).

## Requirements

- macOS 26.0 (Tahoe) or later
- A GitHub account
- A GitHub personal access token

## Free Trial and Purchase

Issuenator is free to try for 30 days. After that, one purchase unlocks it for good. There is no subscription.

1. The first time you open Issuenator, choose **Start Free Trial**. There is no charge.
2. The 30 days start when you finish setup by adding your first repository.
3. The sidebar shows how much of the trial is left, with an **Unlock** button beside it.

You can buy at any point from **Issuenator → Unlock Issuenator**. If you bought Issuenator before, on this Mac or another one, use **Restore Purchase** on the same screen.

When the trial ends, Issuenator locks until you unlock it. Nothing is deleted: your issues, tags, filters, and settings are all there when you unlock. While it is locked, Issuenator doesn't fetch from GitHub, and the Agent Server is stopped.

## Setting Up Your API Key

Issuenator uses the GitHub GraphQL API to fetch issues from your repositories. You'll need to create a personal access token:

### Creating a Fine-Grained Token (Recommended)

1. Go to [GitHub Settings > Developer settings > Personal access tokens > Fine-grained tokens](https://github.com/settings/tokens?type=beta)
2. Click "Generate new token"
3. Give it a descriptive name like "Issuenator"
4. Set an expiration
5. Under "Repository access", choose which repos to grant access
6. Under "Permissions > Repository permissions", enable:
   - **Issues**: Read-only
   - **Metadata**: Read-only
   - **Pull requests**: Read-only (for linked PR information)
7. Under "Permissions > Account permissions", enable:
   - **Profile**: Read and write (for your username and avatar). We only need read permission, but GitHub doesn't expose read-only for Profile.
8. Click "Generate token" and copy it

### Creating a Classic Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens > Tokens (classic)](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a descriptive name
4. Set an expiration
5. Select scopes:
   - `repo`
   - `user`
6. Click "Generate token" and copy it

### Adding the Token to Issuenator

1. Open Issuenator and start the free trial
2. You'll be prompted to enter your API key
3. Paste your token and click **Create User Profile**
4. Issuenator checks the token with GitHub. Once GitHub accepts it, the token is stored securely in your macOS Keychain

If GitHub rejects the token, you'll see an error and nothing is saved. Check that you copied the whole token and that it hasn't expired, then try again.

## Adding Your First Repository

Once your API key is configured:

1. Enter the full GitHub URL (e.g., `https://github.com/apple/swift`)
2. Choose a color for the repository label
3. Optionally customize fetch frequency and archive settings
4. Click **Add Repository**

Issuenator checks that your token can read the repository before adding it. If you see a permissions error, check the URL, and check that your token has access to that repository. See [API Key Setup](../api-key/#troubleshooting) for details.

Issuenator then fetches the repository's most recent open issues, up to 100. Depending on the repository size, this may take a moment.

A welcome window opens once setup is done, with a short introduction to dashboards, filters and tags, and the Agent Server. You can open it again at any time from **Help → Welcome to Issuenator**.

## Adding More Repositories

After initial setup, use **Cmd+Ctrl+A** or **Repositories → Add Repository** to add more repos.

### Add One at a Time

1. On the **Add One** tab, enter the full GitHub URL (e.g., `https://github.com/apple/swift`)
2. Optionally set a custom display name
3. Choose a color for the repository
4. Click **Add Repository**

### Add Multiple Repositories

Need to add several repos at once? Use bulk import:

1. Select the **Add Many** tab
2. Enter full repository URLs, one per line:
   ```
   https://github.com/apple/swift
   https://github.com/facebook/react
   https://github.com/microsoft/vscode
   ```
3. Click **Add Repositories**

Colors are automatically assigned to each repository. Issuenator will validate each URL and fetch each repository's most recent open issues.

## Next Steps

- Learn about the different [Dashboards](../dashboards/) and how to use them
- Set up [Filters & Tags](../filters-tags/) to organize issues automatically
- Customize [Settings](../settings/) to match your workflow
- Enable the [Agent Server](../agent-server/) to let your favorite agent help you triage
