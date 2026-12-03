# photoai-design-tools (agent skill)

An [Agent Skills](https://agentskills.io) `SKILL.md` that teaches any compatible agent (Manus, Claude Code, Cursor, and others) how to use PhotoAI Company's free design and image tools through their MCP server.

- Site: https://photoai.company
- MCP: `https://mcp.photoai.company/mcp` (streamable HTTP, no auth)
- REST: `https://mcp.photoai.company/v1` (OpenAPI: `https://mcp.photoai.company/v1/openapi.json`)

45 tools: create and edit designs, text, images, background removal, filters, templates, brand kits, export. Core tools need no account or API key.

## Install in Manus

Skills tab -> **+ Add** -> **Import from GitHub** -> paste `https://github.com/billythompsons/photoai-skill`.

Or download this repo as a zip and use **Upload a skill**.

## Use

Type `/` in a Manus chat and pick the skill, or ask for the task directly ("make an Instagram quote post", "remove this image's background") and the agent will drive the PhotoAI tools and return the finished result.

## Contents

- `SKILL.md` - the skill: connection, the 45 tools by group, access keys, free-allowance notes, and examples.
- `LICENSE` - MIT.
