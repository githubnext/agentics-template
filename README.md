# agentics-template

A template to get started with [GitHub Agentic Workflows](https://githubnext.github.io/gh-aw/).

## Quick Setup

To use Copilot in your workflows, configure a GitHub token:

1. **Create a Personal Access Token with Copilot Requests permission:**
   - Go to [GitHub Settings > Personal Access Tokens > Fine-grained tokens](https://github.com/settings/personal-access-tokens/new)
   - Click **Generate new token**
   - Fill in the token details:
     - **Token name**: Enter a descriptive name (e.g., "Agentic Workflows Token")
     - **Expiration**: Select an expiration period (recommended: 90 days or custom)
     - **Repository access**: Choose the repository or repositories where you want to use this token
       - Select **Only select repositories** and choose this repository
       - Or select **All repositories** if you want to use it across multiple repositories
   - Scroll down to **Account permissions** section
   - Find **Copilot** in the permissions list and set it to **Read and write** (this enables Copilot Requests)
   - Click **Generate token** at the bottom of the page
   - **Important**: Copy the token immediately and save it securely. You won't be able to see it again!
     - The token will start with `github_pat_`
     - Store it in a password manager or secure note

2. **Add the token as a repository secret:**
   - Navigate to your repository on GitHub
   - Go to **Settings** > **Secrets and variables** > **Actions**
   - Click **New repository secret**
   - Enter the secret details:
     - **Name**: `COPILOT_GITHUB_TOKEN`
     - **Secret**: Paste the token you copied in step 1
   - Click **Add secret** to save

## Learn More

- [GitHub Agentic Workflows Documentation](https://githubnext.github.io/gh-aw/)
- [Token Configuration Reference](https://github.com/githubnext/gh-aw/blob/main/docs/src/content/docs/reference/tokens.md)
