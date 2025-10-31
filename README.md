## Intent
This repository is a playground for cursor driven PM workflows for the Luciq PM team. 

# Actions
Right now this repo contains two basic Cursor commands.
* Initiative Draft - `/initiative-draft` - [Details](/.cursor/commands/initiative-draft.md)
* Research Topic - `/research-draft` - [Details](/.cursor/commands/research-draft.md)
* Review Product Review Comments - `/product-review-comments-check` - [Details](/.cursor/commands/product-review-comments-check.md) 
  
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
