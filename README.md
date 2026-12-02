# narqo collage MCP

A remote [MCP](https://modelcontextprotocol.io) server that lets Claude, ChatGPT and other MCP Apps hosts make photo
collages with [narqo.com](https://narqo.com/photo-collage-maker).

**Endpoint:** `https://mcp.narqo.com/mcp` (Streamable HTTP, no sign-in, no API key)

## Tools

- `suggest_collage(purpose, platform, photo_count, mood)` — picks a canvas size, layout and look for the occasion
  (story, post, print, wallpaper…) and returns a narqo.com link that opens the same setup in the browser.
- `open_collage_editor(size, layout, gap, margin, background, fit, photos?)` — shows narqo's collage editor inline
  in the chat (MCP Apps UI). You pick or drop photos inside it, adjust the layout and download the result.

## Add it

- **Claude:** Settings → Connectors → Add custom connector → `https://mcp.narqo.com/mcp`
- **ChatGPT:** Settings → Connectors (developer mode) → add a custom MCP server with the same URL
- **Other clients:** any MCP client that supports remote Streamable HTTP servers.

Then ask, for example: *"Make a 4-photo Instagram story collage for a birthday."*

## Privacy

Photos are chosen inside the editor and drawn in your browser. They are not uploaded to the MCP server or to
narqo.com. The server only receives the tool arguments above (size, layout, mood and so on).

## About

narqo is a set of free image tools that run in the browser: HEIC to JPG, crop, resize, compress, metadata
editing and the photo collage maker. https://narqo.com
