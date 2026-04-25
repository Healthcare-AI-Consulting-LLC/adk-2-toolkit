---
name: workflow-agent-scaffold
description: >
  Use this skill to scaffold an ADK 2.0 Workflow Agent — Sequential, Loop, or
  Parallel — for deterministic multi-step pipelines. Triggers on: "ADK
  sequential agent", "build an ADK pipeline", "loop agent that retries",
  "run agents in parallel", "ADK workflow agent", "chain ADK agents",
  "deterministic agent flow". Generates SequentialAgent / LoopAgent /
  ParallelAgent code wiring N sub-LlmAgents in the requested topology, with
  termination conditions for loops. Use when control flow is fixed and
  deterministic — for code-driven branching/iteration use
  dynamic-workflow-builder, for graph-routed workflows use graph-workflow-designer.
---

# workflow-agent-scaffold

Scaffold deterministic workflow agents in ADK 2.0.

## Three topologies

| Class | Use when |
|---|---|
| `SequentialAgent` | Steps must run in order; output of step N feeds step N+1 |
| `LoopAgent` | Repeat a sub-agent until a termination condition fires |
| `ParallelAgent` | Run independent sub-agents concurrently and collect results |

## Inputs to gather

- Topology: sequential / loop / parallel
- N sub-agent names + purposes
- For loops: max_iterations and/or termination predicate
- For sequential: shared state keys (output_key per step)

## Sequential template

```python
from google.adk.agents import LlmAgent, SequentialAgent

researcher = LlmAgent(
    name="researcher",
    model="gemini-2.5-flash",
    instruction="Research the topic and write findings to state['research'].",
    output_key="research",
)
writer = LlmAgent(
    name="writer",
    model="gemini-2.5-pro",
    instruction="Using state['research'], write a 500-word brief.",
    output_key="brief",
)

root_agent = SequentialAgent(
    name="research_then_write",
    sub_agents=[researcher, writer],
)
```

## Loop template

```python
from google.adk.agents import LlmAgent, LoopAgent

drafter = LlmAgent(
    name="drafter",
    model="gemini-2.5-flash",
    instruction="Draft a response. If state['quality'] != 'approved', revise.",
    output_key="draft",
)

root_agent = LoopAgent(
    name="iterative_drafter",
    sub_agents=[drafter],
    max_iterations=5,
)
```

## Parallel template

```python
from google.adk.agents import LlmAgent, ParallelAgent

news = LlmAgent(name="news_search", model="gemini-2.5-flash", output_key="news")
weather = LlmAgent(name="weather_check", model="gemini-2.5-flash", output_key="weather")
stocks = LlmAgent(name="stock_check", model="gemini-2.5-flash", output_key="stocks")

root_agent = ParallelAgent(
    name="morning_briefing",
    sub_agents=[news, weather, stocks],
)
```

## Validation

- Each sub-agent has unique `name`
- For sequential: `output_key`s don't collide
- For loop: `max_iterations` is set (avoid infinite loops)
- For parallel: sub-agents are truly independent (no shared writable state)
