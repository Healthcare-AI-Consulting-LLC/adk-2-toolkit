---
description: Add a tool to an ADK 2.0 agent (function, MCP, OpenAPI, HITL-guarded, or grounded search)
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to add a tool to an existing ADK 2.0 agent. Request is in $ARGUMENTS.

1. Read the current `agent.py` (or pointed-at file) to understand the agent and existing tools.

2. Pick the right skill based on the tool's source:
   - Pure Python function → **function-tool-author**
   - MCP server (stdio or HTTP) → **mcp-tool-integrator**
   - REST API with OpenAPI/Swagger spec → **openapi-tool-generator**
   - Destructive / paid / sensitive tool → wrap with **tool-confirmation-hitl**
   - Web search needed → **google-search-grounding**

3. For HITL: any of the above can be wrapped with `require_confirmation()`. Suggest this for delete/send/charge operations.

4. Write the new tool, edit `agent.py` to add it to `tools=[]`, and update the agent's `instruction` if needed so the LLM knows when to call the tool.

5. Smoke test: `adk web` and ask a question that should trigger the tool.
