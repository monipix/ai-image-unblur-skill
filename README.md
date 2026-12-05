# Monipix: Unblur Image (`monipix-unblur-image`)

Apply optical sharpening filters to blurry photos, text, receipts, documents, and portraits with before/after Laplacian sharpness metrics using Monipix.

Powered by **Monipix** Remote MCP (`https://unblur-image.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-image-unblur-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-image-unblur-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-unblur-image": {
      "url": "https://unblur-image.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Apply text_document_crisp optical sharpening to this attached receipt photo`
- `Sharpen this blurry portrait photo with portrait_detail mode and balanced strength`
- `List all 5 optical unblur modes and explain which one fits blurry text`

## Links
- Product page: https://monipix.com/
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
