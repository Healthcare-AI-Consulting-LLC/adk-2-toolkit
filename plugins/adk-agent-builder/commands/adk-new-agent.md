---
description: Scaffold a new Google ADK 2.0 agent (LlmAgent, workflow, custom, or no-code config)
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to scaffold a new ADK 2.0 agent. Their request is in $ARGUMENTS.

1. Determine which agent type fits:
   - Single LlmAgent → use the **llm-agent-scaffold** skill
   - Sequential / Loop / Parallel pipeline → use **workflow-agent-scaffold**
   - Custom Python (BaseAgent subclass) → use **custom-agent-scaffold**
   - Declarative YAML/JSON → use **agent-config-no-code**
   - Multi-provider routing (Claude, Ollama, etc.) → use **multi-model-router**

2. If the choice is ambiguous, ask the user one clarifying question.

3. Apply the chosen skill. Create `agent.py` (or `agent.yaml`) in the current directory unless the user specifies otherwise.

4. After writing, print the launch command:
   ```
   pip install google-adk --pre
   adk web      # or: adk run agent.py
   ```
