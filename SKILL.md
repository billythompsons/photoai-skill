---
name: photoai-design-tools
description: Drive PhotoAI Company's free design and image tools through its MCP server - create and edit designs, add text and images, remove backgrounds, apply filters and brand kits, use templates, and export finished images. Use when the user asks to make or edit a social post, thumbnail, resume, slide, QR code, branded graphic, or any image task the PhotoAI tool set covers. Core tools need no account or API key.
---

# PhotoAI design tools

PhotoAI Company (https://photoai.company) exposes its design studio as 45 MCP tools, so an agent can create and edit real designs and return finished results. The core tools work with no PhotoAI account and no API key.

## Connect

Server URL: `https://mcp.photoai.company/mcp` (streamable HTTP, no auth).

Client config example:

```json
{
  "mcpServers": {
    "photoai": { "url": "https://mcp.photoai.company/mcp" }
  }
}
```

Run `tools/list` to see the live tool set and schemas. A REST API with the same operations is at `https://mcp.photoai.company/v1` (OpenAPI: `https://mcp.photoai.company/v1/openapi.json`).

## How the tools fit together

A typical workflow is: `create_design` -> add content (`add_text`, `add_image`, `add_shape`, `add_qr`) -> style it (`apply_text_style`, `apply_color_palette`, `apply_brand_kit`) -> `export_design` to get the finished file.

Tool groups (45 tools total):

- **Designs**: create_design, get_design, list_designs, duplicate_design, resize_design, merge_designs, import_design, export_design, generate_design, list_templates, apply_template.
- **Content**: add_text, list_fonts, apply_text_style, suggest_font_pairing, add_image, upload_asset, list_assets, search_stock_media, add_shape, add_qr.
- **Image editing**: remove_background, apply_photo_filter, adjust_image.
- **Layout**: list_layers, reorder_layer, list_pages, add_page, set_active_page, duplicate_page, reorder_page, delete_page, update_element, delete_element, undo_last_change, align_elements, group_elements.
- **Brand**: create_brand_kit, get_brand_kit, apply_brand_kit, apply_color_palette, suggest_color_palette.
- **Access**: claim_design_key, create_read_key, revoke_read_keys.

## Access keys (the one stateful part)

- Most editing operations on an existing design need that design's `access_key`, which is returned when the design is created. Store it and pass it back on later calls; `claim_design_key` re-registers a key the caller already holds.
- `create_read_key` makes a read-only key you can hand to someone else; `revoke_read_keys` withdraws them.
- AI generation and background removal on saved designs run behind a shared daily free allowance (two attempts per day, resetting at 00:00 UTC). Background removal on an image URL is not metered.

## Example (JSON-RPC)

```
curl -s -X POST https://mcp.photoai.company/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"list_templates","arguments":{}}}'
```

Returns the template catalog (Instagram post, YouTube thumbnail, story, A4 resume, slide, and more) with template IDs to pass to `apply_template`.

## Notes

- The same tools are free for people in the browser at https://photoai.company; the MCP server is the agent path to the same operations.
- Do not claim a result until the tool returned it: `export_design` is what produces the deliverable file.
- Purchases, accounts and storage connections (Dropbox, Box) stay on the website; they are not part of this skill.
