---
description: Generate eval sets, custom metrics, simulations, and run optimization for ADK 2.0 agents
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to evaluate or optimize an ADK 2.0 agent. Request is in $ARGUMENTS.

1. Identify the eval task:
   - Need test cases → **eval-set-generator** (writes `.evalset.json`)
   - Default metrics insufficient → **custom-metric-builder**
   - Multi-turn or persona-driven testing → **user-simulation-runner**
   - Mock external services for deterministic eval → **environment-simulation**
   - Auto-improve agent against eval set → **agent-optimization-loop**

2. Inspect the existing agent.py to understand tools and expected behavior.

3. Generate the eval set first if missing. Aim for ≥10 cases covering: happy path, edges, tool-required, tool-forbidden, adversarial.

4. Run:
   ```bash
   adk eval ./agent.py ./eval_set.evalset.json
   adk eval ./agent.py ./eval_set.evalset.json --num_runs 3
   ```

5. Report pass rate, per-case failures, and any latency outliers. If the user asked for optimization, then chain into `agent-optimization-loop` after baseline eval is captured.
