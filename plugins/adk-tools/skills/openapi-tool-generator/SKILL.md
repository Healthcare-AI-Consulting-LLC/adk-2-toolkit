---
name: openapi-tool-generator
description: >
  Use this skill to expose a REST API as ADK 2.0 tools by pointing at its
  OpenAPI / Swagger spec. Triggers on: "ADK OpenAPI tool", "Swagger to ADK",
  "REST API as ADK tools", "ADK from OpenAPI spec", "expose REST endpoints
  to agent", "ADK OpenAPIToolset", "auto-generate ADK tools from spec".
  Generates an OpenAPIToolset bound to a spec file or URL — every operation
  becomes a callable tool with auto-derived parameters and types.
---

# openapi-tool-generator

Turn a REST API's OpenAPI 3.x spec into ADK 2.0 tools automatically. Each spec operation becomes one tool.

## When to use

- You have a Swagger/OpenAPI spec for an internal or third-party API
- You want a bulk integration without hand-writing one tool per endpoint
- The API is well-typed and the spec is current

## Template

```python
from google.adk.agents import LlmAgent
from google.adk.tools.openapi_tool import OpenAPIToolset
from google.adk.tools.openapi_tool.auth import AuthScheme, AuthCredential

petstore_toolset = OpenAPIToolset(
    spec_path="./petstore.openapi.yaml",  # or spec_url=
    auth_scheme=AuthScheme(type="apiKey", in_="header", name="X-API-Key"),
    auth_credential=AuthCredential(api_key_env="PETSTORE_API_KEY"),
)

root_agent = LlmAgent(
    name="pet_store_agent",
    model="gemini-2.5-flash",
    instruction="Help the user manage pets in the store inventory.",
    tools=[petstore_toolset],
)
```

## From URL

```python
toolset = OpenAPIToolset(
    spec_url="https://api.example.com/openapi.json",
)
```

## Filtering operations

```python
toolset = OpenAPIToolset(
    spec_path="./petstore.openapi.yaml",
    operation_filter=["listPets", "getPetById", "addPet"],
)
```

## Auth schemes supported

| Scheme | Config |
|---|---|
| API Key | `type="apiKey"`, in `header`/`query`/`cookie` |
| Bearer | `type="http"`, `scheme="bearer"` |
| OAuth2 | `type="oauth2"`, with flows config |
| Basic | `type="http"`, `scheme="basic"` |

## How operation → tool mapping works

| OpenAPI | ADK tool |
|---|---|
| `operationId` | tool name |
| `summary` | tool description (first line) |
| `description` | tool description (full) |
| Path/query/header params | tool parameters |
| `requestBody` schema | tool body parameter |
| `responses[200]` schema | tool return type hint |

## Validation

- Spec validates: `npx @apidevtools/swagger-cli validate ./petstore.openapi.yaml`
- All operations have `operationId` (else ADK auto-derives — review for collisions)
- Auth credentials in env, not in spec
- Smoke test one operation manually before binding to agent
