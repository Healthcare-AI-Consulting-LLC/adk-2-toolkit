---
description: Bootstrap an ADK 2.0 streaming agent on Gemini Live (audio, vision, or tool-streaming)
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants a streaming ADK 2.0 agent. Request is in $ARGUMENTS.

1. Determine the modality mix:
   - Just need streaming setup at all → **gemini-live-bootstrap**
   - Voice in / voice out → **audio-streaming-agent**
   - Camera / screen frames in → **vision-streaming-agent**
   - Streaming agent that also calls tools mid-stream → **bidirectional-tool-streaming**

2. Confirm Gemini Live model (`gemini-2.5-flash-live` or equivalent) is available in the user's region/project.

3. Generate:
   - `server.py` (FastAPI WebSocket endpoint)
   - `agent.py` (streaming-configured `LlmAgent`)
   - Minimal client snippet (HTML/JS) for testing

4. Run instructions:
   ```
   pip install google-adk[extensions] --pre
   uvicorn server:app --host 0.0.0.0 --port 8000
   ```

5. Validate: WebSocket upgrades cleanly, first stream chunk arrives within 1s.
