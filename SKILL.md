# AI Code Review Pipeline

Automated AI code review: GitHub MCP for PR access, semantic code analysis via Serena, custom review rules and checklists, plus CI integration to run reviews on every PR. Set up your agent as a tireless code reviewer.

## What This Stack Includes

- **github/github-mcp-server** (⭐27255) — GitHub's official MCP Server
- **yusufkaraaslan/Skill_Seekers** (⭐9863) — Convert documentation websites, GitHub repositories, and PDFs into Claude AI skills with automatic conflict detection
- **oraios/serena** (⭐20662) — A powerful coding agent toolkit providing semantic retrieval and editing capabilities (MCP server & other integrations)
- **isaacphi/mcp-language-server** (⭐1454) — mcp-language-server gives MCP enabled clients access semantic tools like get definition, references, rename, and diagnostics.
- **anthropics/claude-plugins-official** (⭐8365) — Official, Anthropic-managed directory of high quality Claude Code Plugins.
- **SamurAIGPT/Generative-Media-Skills** (⭐2796) — Multi-modal Generative Media Skills for AI Agents (Claude Code, Cursor, Gemini CLI). High-quality image, video, and audio generation powered by muapi.ai.

## Prerequisites

- A terminal with an AI coding agent installed (Claude Code, Cursor, Gemini CLI, or compatible)
- Node.js 18+ and npm/pnpm
- Git configured with GitHub access

## Setup Instructions

### 1. Create a workspace

Create a new directory for this stack's configuration, or use your existing project:

```
mkdir -p ~/.ai-stack && cd ~/.ai-stack
```

### 2. Install tools

Install each component. Adapt commands for your platform (the agent should resolve brew/apt/pacman automatically):

#### github-mcp-server

Install from: https://github.com/github/github-mcp-server
Follow the repo's installation instructions.

#### Skill_Seekers

Install from: https://github.com/yusufkaraaslan/Skill_Seekers
Follow the repo's installation instructions.

#### serena

Install from: https://github.com/oraios/serena
Follow the repo's installation instructions.

#### mcp-language-server

Install from: https://github.com/isaacphi/mcp-language-server
Follow the repo's installation instructions.

#### claude-plugins-official

Install from: https://github.com/anthropics/claude-plugins-official
Follow the repo's installation instructions.

#### Generative-Media-Skills

Install from: https://github.com/SamurAIGPT/Generative-Media-Skills
Follow the repo's installation instructions.


### 3. Configure integration



### 4. Verify setup

Test that all components are working:

- Run a simple task that exercises the stack
- Check that all integrations respond correctly

## Tags

`claude-code` `git` `code-review` `ci-cd`
