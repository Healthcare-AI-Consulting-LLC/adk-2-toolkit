---
description: Configure ADK 2.0 sessions, memory, rewind, or artifacts
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to configure ADK 2.0 session/memory behavior. Request is in $ARGUMENTS.

1. Determine which subsystem they need:
   - Time-travel / undo a turn → **session-rewind-checkpoint**
   - Move sessions across backends or users → **session-migrate**
   - Long conversation hitting token limits → **context-cache-compress**
   - Files / images / audio in sessions → **artifact-handler**

2. Identify the existing storage backend:
   - In-memory (dev) → `InMemorySessionService`
   - Persistent (prod) → `VertexAiSessionService`

3. Apply the relevant skill. For prod migrations from in-memory → Vertex, use both `session-migrate` and update the `Runner` configuration.

4. Validate: rewindable sessions need persistent storage to survive restarts; warn the user if they're using in-memory + rewind in production.
