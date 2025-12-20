# agentics-template
A template to get started with GitHub Agentic Workflows

## Getting Started

This repository is a template for creating GitHub Agentic Workflows. Agentic workflows allow you to use AI agents (like GitHub Copilot) to automate tasks in your repository.

## Configuring Tokens for Agentic Workflows

GitHub Agentic Workflows require specific tokens to authenticate with various services. GitHub Actions always provides `GITHUB_TOKEN` automatically, but for advanced features like Copilot workflows, you'll need to configure additional tokens.

### Quick Start: Tokens You Need to Configure

Create these repository secrets based on what features you need:

| When you need this... | Secret to create | Notes |
|----------------------|------------------|-------|
| Cross-repo operations / remote GitHub tools | `GH_AW_GITHUB_TOKEN` | PAT or app token with cross-repo access |
| Copilot workflows (CLI, engine, agent tasks, etc.) | `COPILOT_GITHUB_TOKEN` | Needs Copilot Requests permission and repo access |
| Assigning agents/bots to issues or pull requests | `GH_AW_AGENT_TOKEN` | Used by `assign-to-agent` and Copilot assignee/reviewer flows |
| Any GitHub Projects v2 operations | `GH_AW_PROJECT_GITHUB_TOKEN` | **Required** for `update-project`. Default `GITHUB_TOKEN` cannot access Projects v2 API |
| Isolating MCP server permissions (advanced optional) | `GH_AW_GITHUB_MCP_SERVER_TOKEN` | Only if you want MCP to use a different token than other jobs |

### Step-by-Step: Configuring Tokens for Copilot

Follow these steps to set up GitHub Copilot in your agentic workflows:

#### 1. Install the GitHub Agentic Workflows CLI

```bash
gh extension install githubnext/gh-aw
```

If you encounter authentication issues, use the standalone installer:

```bash
curl -O https://raw.githubusercontent.com/githubnext/gh-aw/main/install-gh-aw.sh
chmod +x install-gh-aw.sh
./install-gh-aw.sh
```

#### 2. Create a Personal Access Token for Copilot

1. Go to [GitHub Personal Access Tokens settings](https://github.com/settings/personal-access-tokens/new)
2. Configure the token:
   - **Resource owner**: Your user account (not organization)
   - **Repository access**: "Public repositories" or select specific repos
   - **Permissions**: Select "Copilot Requests" (required)
3. Generate the token and copy it

#### 3. Set the Copilot Token as a Repository Secret

Use the CLI to create the secret in your repository:

```bash
# Set COPILOT_GITHUB_TOKEN for the current repository
gh aw secrets set COPILOT_GITHUB_TOKEN --value "YOUR_COPILOT_PAT"

# Alternative: Use environment variable
export MY_COPILOT_TOKEN="YOUR_COPILOT_PAT"
gh aw secrets set COPILOT_GITHUB_TOKEN --value-from-env MY_COPILOT_TOKEN

# Alternative: Pipe from stdin
echo "YOUR_COPILOT_PAT" | gh aw secrets set COPILOT_GITHUB_TOKEN
```

#### 4. (Optional) Configure Additional Tokens

If you need additional capabilities, configure these tokens:

```bash
# For cross-repository operations
gh aw secrets set GH_AW_GITHUB_TOKEN --value "YOUR_PAT"

# For agent assignment operations
gh aw secrets set GH_AW_AGENT_TOKEN --value "YOUR_AGENT_PAT"

# For GitHub Projects v2 operations
gh aw secrets set GH_AW_PROJECT_GITHUB_TOKEN --value "YOUR_PROJECT_PAT"
```

#### 5. Use the Bootstrap Helper

Check which tokens are configured and get recommendations:

```bash
# Check which recommended token secrets exist
gh aw secrets bootstrap

# Initialize repository with token checks for specific engine
gh aw init --tokens --engine copilot
```

### Token Types and Permissions

#### `COPILOT_GITHUB_TOKEN` (Copilot Authentication)

**Required for:**
- `engine: copilot` workflows
- `create-agent-task:` safe outputs
- Assigning `copilot` as issue assignee
- Adding `copilot` as PR reviewer

**Required permissions:**
- Copilot Requests (required)
- Repository access (read or write depending on use case)

#### `GH_AW_GITHUB_TOKEN` (Enhanced PAT)

**Required for:**
- Cross-repository operations
- Remote GitHub tools mode
- Codex engine operations with GitHub MCP

**Required permissions:**
- Contents: Read (minimum) or Read+Write (for PRs)
- Issues: Read+Write (for issue operations)
- Pull requests: Read+Write (for PR operations)

#### `GH_AW_AGENT_TOKEN` (Agent Assignment)

**Required for:**
- `assign-to-agent:` safe outputs
- Programmatic agent assignment operations

**Required permissions:**
- Actions: Write
- Contents: Write
- Issues: Write
- Pull requests: Write

#### `GH_AW_PROJECT_GITHUB_TOKEN` (GitHub Projects v2)

**Required for:**
- Any GitHub Projects v2 operations
- `update-project` safe outputs

**Required permissions:**
- For User-owned Projects: Classic PAT with `project` scope
- For Organization-owned Projects (option 1): Classic PAT with `project` + `read:org` scopes
- For Organization-owned Projects (option 2): Fine-grained PAT with explicit Organization access + Projects: Read+Write

### Security Best Practices

1. **Use least privilege**: Grant tokens only the permissions they need
2. **Scope permissions at the job level**: Use `permissions:` in your workflow to limit token scope
   ```yaml
   permissions:
     contents: read
     pull-requests: write
   ```
3. **Use fine-grained PATs**: Prefer fine-grained Personal Access Tokens over classic PATs when possible
4. **Limit repository access**: Only grant access to repositories that need it
5. **Use GitHub Environments**: For sensitive tokens, use GitHub Environments with required reviewers
6. **Rotate tokens regularly**: Update your tokens periodically for better security

### Example Workflow Using Copilot

Here's a simple workflow that uses Copilot to respond to issue comments:

```yaml
---
on:
  issue_comment:
    types: [created]
permissions:
  contents: read
  issues: write
engine: copilot
---

# Copilot Issue Helper

Respond to the user's comment on issue #${{ github.event.issue.number }}:

"${{ needs.activation.outputs.text }}"

Provide a helpful response based on the repository context.
```

> **Note**: The `needs.activation.outputs.text` variable is automatically provided by the agentic workflows system. It contains sanitized content from the triggering event (in this case, the comment body) with security protections including @mention neutralization (converts `@user` to `` `@user` ``), bot trigger protection, XML tag safety, and URI filtering.

After creating this workflow file as `.github/workflows/copilot-helper.md` (note: agentic workflows use `.md` files, not `.yml`), compile it:

```bash
gh aw compile copilot-helper
```

This will generate `.github/workflows/copilot-helper.lock.yml`, which is the actual GitHub Actions workflow file that will run.

## Next Steps

1. **Explore the documentation**: Check `.github/aw/github-agentic-workflows.md` for comprehensive workflow documentation
2. **Create your first workflow**: Start with a simple workflow and iterate
3. **Test in a safe environment**: Use a test repository to experiment
4. **Monitor usage**: Use `gh aw logs` to track workflow runs and costs

## Additional Resources

- [GitHub Agentic Workflows Documentation](https://githubnext.github.io/gh-aw/)
- [Token Reference](https://github.com/githubnext/gh-aw/blob/main/docs/src/content/docs/reference/tokens.md)
- [CLI Documentation](https://githubnext.github.io/gh-aw/setup/cli/)
