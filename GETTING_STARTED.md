# Getting Started

This public repo provides Microsoft Fabric architecture guidance and optional AI-assisted review workflows. **You can browse the docs without cloning the repo, signing in, using Copilot, or having Fabric access.** No coding is required.

Choose a path:

- [Browse the guidance](#1-browse-the-guidance)
- [Use Copilot in VS Code for an architecture review](#2-run-a-review-with-copilot-in-vs-code)
- [Use GitHub Copilot CLI](#3-use-github-copilot-cli)

## What you need

| Goal | Requirements |
|------|--------------|
| Read the documentation on GitHub | A web browser |
| Clone and browse locally | Git; no GitHub account is required to clone this public repo |
| Ask Copilot to review a design | A GitHub account and GitHub Copilot access in VS Code or Copilot CLI |
| Validate a recommendation in your environment | Access to the relevant Fabric tenant, workspace, capacity, and permissions; only needed for environment-specific validation |

Microsoft Learn MCP is configured for this workspace and is optional. It lets Copilot search current Microsoft Learn docs and code samples; the server is public and doesn't require authentication. The AI review can still use the repo's linked references if you don't start MCP. See [Microsoft Learn's MCP getting started guide](https://learn.microsoft.com/en-us/training/support/mcp-get-started) for more about MCP.

## 1. Browse the guidance

Start with the [repository overview](README.md), then open the docs that match your question:

- [Patterns comparison](reference-architectures/patterns-comparison.md) for a side-by-side architecture verdict.
- [Best practices](best-practices/) for recommended implementation patterns.
- [Anti-patterns](anti-patterns/) for common mistakes and alternatives.
- [Security guidance](security/) for identity, data protection, and networking.
- [Fabric data store decision guide](reference-architectures/fabric-data-store-decision-guide.md).
- [Fabric architecture checklist](.github/skills/architecture-checklist/SKILL.md).
- [Solutions catalog](solutions/README.md) for public demos, workshops, and reference implementations.

## 2. Run a review with Copilot in VS Code

### Set up the repo

1. Install [Git](https://git-scm.com/downloads), [VS Code](https://code.visualstudio.com/), and [GitHub Copilot for VS Code](https://code.visualstudio.com/docs/copilot/setup). Sign in to GitHub and confirm Copilot is available.
2. Clone and open the repo:

   ```bash
   git clone https://github.com/jbarry15/fabric-architecture-companion-public.git
   cd fabric-architecture-companion-public
   code .
   ```

3. If VS Code asks whether you trust the workspace, review the repo and trust it to enable its workspace MCP configuration. The [Microsoft Learn MCP server](.vscode/mcp.json) is optional. To start it, open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS), run **MCP: List Servers**, select `microsoft-learn`, and choose **Start Server**. See the [VS Code MCP server setup and management guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers) for details.

### Provide your design and ask for a review

Give Copilot the architecture to review: paste a sanitized design description into chat, or create/open a local Markdown file and attach it to the conversation. Don't commit customer-confidential content, credentials, tenant IDs, or secrets to the public repo. Only submit sensitive design details to Copilot if your organization's policy permits it.

Example prompt:

> Review the architecture in my attached design against this repository's patterns comparison and relevant best practices. Verify current Fabric product behavior with Microsoft Learn when the MCP server is available. Return prioritized findings, trade-offs, assumptions, and links to the guidance.

You can also ask targeted questions without providing a design, for example:

- What are the trade-offs between Direct Lake and DirectQuery for this workload?
- Which anti-patterns should I watch for in a medallion architecture?
- Run the architecture checklist against my design.

Treat AI output as a review aid. Confirm product details against Microsoft Learn and validate tenant-specific permissions, licensing, networking, and settings in your environment.

## 3. Use GitHub Copilot CLI

1. [Install and authenticate GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli).
2. Clone the repo and launch the CLI from its root so it can use the repo's guidance:

   ```bash
   git clone https://github.com/jbarry15/fabric-architecture-companion-public.git
   cd fabric-architecture-companion-public
   copilot
   ```

3. In Copilot CLI, install the Microsoft Learn plugin once:

   ```text
   /plugin install microsoftdocs/mcp
   ```

4. Provide a sanitized design file or paste the architecture into the session, then ask Copilot to review it against the repo's patterns and best practices. Follow the same privacy and validation guidance as the VS Code path.

