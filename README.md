# GitHub MCP Server Setup

This workspace is configured to use the GitHub MCP Server with GitHub Copilot.

## Setup Steps

### 1. Create a GitHub Personal Access Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens > Tokens (classic)](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Give it a descriptive name (e.g., "MCP Server for Copilot")
4. Select the following scopes:
   - `repo` (Full control of private repositories)
   - `read:org` (Read org and team membership)
   - `read:user` (Read user profile data)
   - `user:email` (Access user email addresses)
5. Click "Generate token"
6. **Copy the token immediately** (you won't be able to see it again)

### 2. Configure the Token

1. Open [.vscode/settings.json](.vscode/settings.json)
2. Replace `your_github_token_here` with your actual GitHub Personal Access Token
3. Save the file

### 3. Restart VS Code

After adding your token, restart VS Code to activate the MCP server.

## What You Can Do

Once configured, you can ask GitHub Copilot to:
- Search repositories
- View and create issues
- Check pull requests
- Access repository information
- And more GitHub API operations

## Example Prompts

- "Show me the open issues in my repository"
- "Create a new issue for this bug"
- "List recent pull requests"
- "Search for repositories related to MCP"

## Security Note

⚠️ **Never commit your Personal Access Token to version control!**

Consider adding `.vscode/settings.json` to your `.gitignore` if you plan to share this workspace.
