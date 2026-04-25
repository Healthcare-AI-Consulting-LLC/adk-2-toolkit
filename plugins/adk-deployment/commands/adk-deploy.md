---
description: Deploy an ADK 2.0 agent to Cloud Run, GKE, or Vertex Agent Engine
allowed-tools: ["Read", "Write", "Edit", "Bash"]
---

The user wants to deploy an ADK 2.0 agent. Request is in $ARGUMENTS.

1. Determine the target:
   - Just need it on the web for testing → **adk-web-debug-launcher** (NOT a deploy — local only)
   - Serverless, easy ops → **cloud-run-deployer**
   - Kubernetes, custom networking, GPUs → **gke-deployer**
   - Fully managed by Google → **vertex-agent-engine-deployer**
   - Tune runtime knobs (concurrency, retries) → **agent-runtime-config**

2. If unclear, ask: "How much ops control do you want?" — Cloud Run for low, GKE for high, Agent Engine for none.

3. Verify prereqs are in place:
   - GCP project with billing
   - Required IAM (Vertex AI user, Cloud Run admin, etc.)
   - Service account configured

4. Generate the deploy assets (Dockerfile + server.py for Cloud Run; manifests for GKE; deploy.py for Agent Engine) and the deploy commands.

5. Test post-deploy: `curl <url>/health` then a chat request.

6. Tail logs and confirm the agent serves requests correctly before declaring done.
