---
description: Wire ADK 2.0 logging, tool monitoring, safety policies, and auth
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to add observability or safety controls to an ADK 2.0 agent. Request is in $ARGUMENTS.

1. Identify what they need:
   - Structured logs / tracing → **logging-callback-setup**
   - Tool latency + error dashboards → **tool-monitor-dashboard**
   - Block harmful inputs/outputs, redact PII → **safety-policy-enforcer**
   - Endpoint auth, tool scopes, identity propagation → **auth-framework-config**

2. Recommend layering — production agents typically need ALL FOUR. Suggest applying in this order:
   1. Auth (gate who can call)
   2. Logging (capture everything)
   3. Safety (filter inputs/outputs)
   4. Monitoring (track health over time)

3. Apply the requested skill(s). Each callback handler edits/creates a `callbacks.py` and registers it via the `Runner`.

4. Validate:
   - Run an adversarial test (prompt injection attempt) → safety filter should block
   - Generate fake load → monitoring dashboard shows traffic
   - Inspect Cloud Logging → structured events appear
   - Test with invalid token → endpoint returns 401
