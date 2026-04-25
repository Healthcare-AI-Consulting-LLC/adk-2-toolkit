---
description: Design an ADK 2.0 multi-agent system (coordinator, A2A, graph workflow, or dynamic workflow)
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to design a multi-agent system. Request is in $ARGUMENTS.

1. Determine the topology:
   - Coordinator delegates to specialists → **coordinator-subagent-pattern**
   - Expose an agent over A2A → **a2a-protocol-exposer**
   - Call a remote A2A agent → **a2a-protocol-consumer**
   - Deterministic node/edge routing → **graph-workflow-designer** (new in ADK 2.0)
   - Code-driven runtime composition → **dynamic-workflow-builder** (new in ADK 2.0)

2. If the user describes routing decisions in plain language, prefer coordinator-subagent. If they describe explicit conditions, prefer graph-workflow.

3. Apply the chosen skill and write `agent.py` plus any A2A server file.

4. Confirm: agent IDs are unique, descriptions distinct enough for the LLM to route correctly, no infinite loops in graphs.
