---
name: multi-model-router
description: >
  Use this skill to wire ADK 2.0 agents that route across multiple LLM
  providers — Gemini, Gemma, Anthropic Claude, Ollama, vLLM, LiteLLM,
  Apigee AI Gateway, LiteRT-LM. Triggers on: "use Claude in ADK", "swap
  Gemini for Llama", "ADK with Ollama", "ADK LiteLLM", "ADK multi-provider",
  "route between models in ADK", "fallback model in ADK". Generates
  model-string config or a custom model adapter that ADK passes to the agent's
  model parameter, plus optional cost/latency-aware routing logic.
---

# multi-model-router

ADK 2.0 supports many LLM backends through the `model` parameter. This skill
configures the right model string or adapter for your provider.

## Provider matrix

| Provider | Model parameter |
|---|---|
| Gemini (Vertex / AI Studio) | `"gemini-2.5-flash"`, `"gemini-2.5-pro"` |
| Gemma | `"gemma-3-27b-it"` (via Vertex) |
| Anthropic Claude (LiteLLM) | `LiteLlm(model="anthropic/claude-opus-4-7")` |
| Ollama (LiteLLM) | `LiteLlm(model="ollama/llama3.2")` |
| vLLM | `LiteLlm(model="hosted_vllm/<model>", api_base=...)` |
| Apigee AI Gateway | configured via env vars |
| LiteRT-LM | on-device runtime |

## Direct model string (Gemini)

```python
from google.adk.agents import LlmAgent

root_agent = LlmAgent(
    name="fast_agent",
    model="gemini-2.5-flash",
    instruction="...",
)
```

## LiteLLM adapter (Claude / Ollama / vLLM)

```python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm

root_agent = LlmAgent(
    name="claude_agent",
    model=LiteLlm(model="anthropic/claude-opus-4-7"),
    instruction="You are running on Anthropic Claude via LiteLLM.",
)
```

Set `ANTHROPIC_API_KEY` (or provider-equivalent) in env.

## Cost-aware fallback router

```python
from google.adk.agents import LlmAgent, BaseAgent
from google.adk.models.lite_llm import LiteLlm

# Tier 1: cheap fast model
fast = LlmAgent(name="fast", model="gemini-2.5-flash", instruction="Answer concisely.")
# Tier 2: heavy reasoner if fast model defers
heavy = LlmAgent(
    name="heavy",
    model=LiteLlm(model="anthropic/claude-opus-4-7"),
    instruction="Tackle the hard reasoning task left over by fast agent.",
)

# Compose them in a SequentialAgent — fast runs first, writes a 'needs_escalation'
# state flag, heavy reads it. (See workflow-agent-scaffold for full pattern.)
```

## Local Ollama for offline dev

```python
LiteLlm(model="ollama/llama3.2", api_base="http://localhost:11434")
```

## Validation

- Set provider API keys in `.env` (`GOOGLE_API_KEY`, `ANTHROPIC_API_KEY`, etc.)
- Verify `pip install google-adk[extensions]` if using LiteLLM
- Test each model standalone before wiring into a workflow
