---
name: google-search-grounding
description: >
  Use this skill to add Google Search grounding to an ADK 2.0 agent for
  factual, up-to-date answers with citations. Triggers on: "ground ADK
  agent with search", "Google Search in ADK", "ADK with web search",
  "grounding agent answers", "real-time search ADK", "cite sources ADK",
  "ADK google_search tool", "search grounding". Generates an agent bound
  to the built-in google_search tool with instruction text that forces
  citation of sources.
---

# google-search-grounding

Bind the `google_search` tool to an ADK 2.0 agent so its answers stay current and cite sources.

## When to use

- Answers must reflect the live web (news, prices, recent events)
- Compliance requires citation
- Replacing a vanilla LLM that hallucinates dates/figures

## Template

```python
from google.adk.agents import LlmAgent
from google.adk.tools import google_search

root_agent = LlmAgent(
    name="grounded_research",
    model="gemini-2.5-flash",
    description="Answers research questions with live web grounding and citations.",
    instruction=(
        "You are a research assistant. ALWAYS use google_search before answering "
        "questions about facts, dates, prices, or current events. Quote each claim "
        "with a [source: URL] inline citation. If search returns nothing relevant, "
        "say so explicitly — do NOT speculate."
    ),
    tools=[google_search],
)
```

## Citation enforcement

If the LLM ignores the citation rule, tighten the instruction:

```python
instruction=(
    "Format every factual statement as: 'Claim. [source: URL]'. "
    "Statements without citations are FORBIDDEN. If you cannot find a source, "
    "say 'I could not verify this.'"
)
```

## Combining with custom search

```python
from google.adk.tools import google_search

def my_internal_search(query: str) -> list[dict]:
    """Search internal knowledge base. Returns list of {title, url, snippet}."""
    ...

root_agent = LlmAgent(
    ...,
    tools=[google_search, my_internal_search],
    instruction=(
        "Use my_internal_search FIRST for company-specific questions. "
        "Use google_search for public information. Cite both."
    ),
)
```

## Limits & caveats

- `google_search` requires Vertex AI / AI Studio access to Gemini grounding API
- Rate limits apply — see Google Cloud quotas
- Search results have a freshness lag (minutes to hours)
- Don't use for harmful-query domains; pair with safety-policy-enforcer

## Validation

- Test with prompts requiring fresh data (today's headlines, current price of X)
- Verify citations are real URLs (LLMs occasionally fabricate URLs — search grounding reduces this but doesn't eliminate)
- Compare with/without grounding to confirm behavioral difference
