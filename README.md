# luciq-product

A **Cursor-driven PM workflow playground** for the Luciq PM team at Instabug. It provides AI-assisted commands to help product managers with common tasks.

## Purpose

This repo serves as an experimental workspace for automating product management workflows using Cursor's AI capabilities.

## Structure

```
├── .cursor/commands/     # Cursor slash commands
├── initiatives/          # Initiative drafts
├── research/             # Research documents
└── specs/
    ├── 00 - Draft/       # Work in progress specs
    ├── 01 - Active/      # Active specifications
    ├── 02 - Archive/     # Archived specs
    └── Templates/        # P0, P1, P2 spec templates
```

## Available Commands

| Command | Purpose |
|---------|---------|
| `/initiative-draft` | Guides creation of initiative proposals by asking questions and drafting markdown, then publishing to Confluence |
| `/research-draft` | Performs internet research on topics, comparing competitors and current Luciq product state |
| `/product-review-comments-check` | Fetches Confluence doc comments, prioritizes them, and suggests responses |

For details, see:
- [Initiative Draft](/.cursor/commands/initiative-draft.md)
- [Research Draft](/.cursor/commands/research-draft.md)
- [Product Review Comments Check](/.cursor/commands/product-review-comments-check.md)

## Integration Points

- **Confluence** - For publishing initiatives and research documents
- **Figma MCP** - Design integration
- **Atlassian MCP** - Direct Confluence/Jira integration

## Spec Templates

The project includes structured templates (P0, P1, P2) for product specs following a phased approach:
- **P0**: Idea exploration - problem breakdown, competitor analysis, opportunity mapping
- **P1/P2**: More detailed specification phases

# Setup

## Cursor Setup

### Helpful Settings

#### Make Markdown Files Automatically Open Rendered
* In the UI search for "Editor Associations" in VSCode Settings (Cursor > Settings > VS Code Settings) and add an association for item = `*.md` and value = `vscode.markdown.preview.editor`. 
* In your `settings.json` you can add
```
"workbench.editorAssociations": {"*.md": "vscode.markdown.preview.editor"}
```

### Helpful MCP Servers
* Figma
* Atlassian - Note, you can't install directly via Cursors Directory. Use [these instructions](https://support.atlassian.com/atlassian-rovo-mcp-server/docs/getting-started-with-the-atlassian-remote-mcp-server/)

Example `mcp.json` file: 
<details>
<summary>mcp.json</summary>

```
{
  "mcpServers": {
    "Figma": {
      "url": "https://mcp.figma.com/mcp",
      "headers": {}
    },
    "Atlassian-MCP-Server": {
      "url": "https://mcp.atlassian.com/v1/sse"
    }
  }
}
```
</details>
