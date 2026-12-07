![schemap examples](.github/og.png)

# schemap examples

27 example maps made with [schemap](https://schemap.marlonmartin.com), the interactive maps of any system that your coding agent writes.

## Contents

- [How the examples are laid out](#how-the-examples-are-laid-out)
- [Architecture](#architecture) (13)
- [Sequence](#sequence) (4)
- [Workflow](#workflow) (3)
- [Lifecycle](#lifecycle) (3)
- [Dataflow](#dataflow) (2)
- [Graph](#graph) (1)
- [Mindmap](#mindmap) (1)

## How the examples are laid out

Each example has its own folder, `<kind>/<name>/`, with three files.

- `map.json` is the map. It validates against [`schemap.schema.json`](schemap.schema.json).
- `map.html` is the offline interactive map. Download it and open it in a browser to select cards, trace paths and play the flow.
- `map.svg` is the static image for markdown.

Maps linked to APIs keep their specs in the same folder (OpenAPI 3, Swagger 2, GraphQL and `.proto`). `architecture/shop-api/trace.json` is a recorded OpenTelemetry request to replay on that map.

```bash
schemap deliver architecture/shop-api/map.json --embed none                                       # rebuild map.html and map.svg
schemap deliver architecture/shop-api/map.json --embed none --trace architecture/shop-api/trace.json  # replay the trace
```

## Architecture

| map | what it shows | files |
| --- | --- | --- |
| [**Assistant platform**](architecture/ai-platform/) | A RAG agent with tools, guardrails and evals | [`map.json`](architecture/ai-platform/map.json) · [`map.html`](architecture/ai-platform/map.html) · [`map.svg`](architecture/ai-platform/map.svg) |
| [**Realtime chat**](architecture/chat-realtime/) | Messages over a WebSocket, presence over server-sent events, both linked to one AsyncAPI spec | [`map.json`](architecture/chat-realtime/map.json) · [`map.html`](architecture/chat-realtime/map.html) · [`map.svg`](architecture/chat-realtime/map.svg) · [`chat.asyncapi.yaml`](architecture/chat-realtime/chat.asyncapi.yaml) |
| [**Report exports**](architecture/exports/) | The dashboard starts an export, polls it until it is ready, then downloads the file | [`map.json`](architecture/exports/map.json) · [`map.html`](architecture/exports/map.html) · [`map.svg`](architecture/exports/map.svg) · [`exports.openapi.yaml`](architecture/exports/exports.openapi.yaml) |
| [**Kubernetes cluster**](architecture/k8s/) | Ingress to pods, with managed data outside | [`map.json`](architecture/k8s/map.json) · [`map.html`](architecture/k8s/map.html) · [`map.svg`](architecture/k8s/map.svg) |
| [**Marketplace**](architecture/marketplace/) | Three services, three specs: OpenAPI 3.1 split over files, Swagger 2.0, and one without operationIds | [`map.json`](architecture/marketplace/map.json) · [`map.html`](architecture/marketplace/map.html) · [`map.svg`](architecture/marketplace/map.svg) · [`marketplace`](architecture/marketplace/marketplace) |
| [**Orders over gRPC**](architecture/orders-grpc/) | Checkout places an order; the orders service calls inventory and payments, each with its own .proto | [`map.json`](architecture/orders-grpc/map.json) · [`map.html`](architecture/orders-grpc/map.html) · [`map.svg`](architecture/orders-grpc/map.svg) · [`grpc`](architecture/orders-grpc/grpc) |
| [**schemap monorepo**](architecture/schemap/) | How the packages depend on each other | [`map.json`](architecture/schemap/map.json) · [`map.html`](architecture/schemap/map.html) · [`map.svg`](architecture/schemap/map.svg) |
| [**Shop database**](architecture/shop/) | PostgreSQL tables and foreign keys | [`map.json`](architecture/shop/map.json) · [`map.html`](architecture/shop/map.html) · [`map.svg`](architecture/shop/map.svg) |
| [**Shop API**](architecture/shop-api/) | Production checkout, linked to its OpenAPI operations | [`map.json`](architecture/shop-api/map.json) · [`map.html`](architecture/shop-api/map.html) · [`map.svg`](architecture/shop-api/map.svg) · [`shop-api.openapi.yaml`](architecture/shop-api/shop-api.openapi.yaml) · [`trace.json`](architecture/shop-api/trace.json) |
| [**Storefront graph**](architecture/storefront-graphql/) | A GraphQL gateway in front of the catalog, cart and orders services | [`map.json`](architecture/storefront-graphql/map.json) · [`map.html`](architecture/storefront-graphql/map.html) · [`map.svg`](architecture/storefront-graphql/map.svg) · [`storefront.graphql`](architecture/storefront-graphql/storefront.graphql) |
| [**Trip agents**](architecture/trip-agents/) | A concierge agent hands planning to another agent over A2A; the planner calls travel tools over MCP | [`map.json`](architecture/trip-agents/map.json) · [`map.html`](architecture/trip-agents/map.html) · [`map.svg`](architecture/trip-agents/map.svg) · [`agents`](architecture/trip-agents/agents) |
| [**Users API**](architecture/users-api/) | One trigger per operation: create, get, update and delete a user | [`map.json`](architecture/users-api/map.json) · [`map.html`](architecture/users-api/map.html) · [`map.svg`](architecture/users-api/map.svg) · [`users-api.openapi.yaml`](architecture/users-api/users-api.openapi.yaml) |
| [**Bookshop**](architecture/web-app/) | Storefront, API and data tier | [`map.json`](architecture/web-app/map.json) · [`map.html`](architecture/web-app/map.html) · [`map.svg`](architecture/web-app/map.svg) |

## Sequence

| map | what it shows | files |
| --- | --- | --- |
| [**Realtime chat message**](sequence/chat/) | WebSocket fan-out through Redis | [`map.json`](sequence/chat/map.json) · [`map.html`](sequence/chat/map.html) · [`map.svg`](sequence/chat/map.svg) |
| [**Checkout request**](sequence/checkout/) | Cache miss, then async payment | [`map.json`](sequence/checkout/map.json) · [`map.html`](sequence/checkout/map.html) · [`map.svg`](sequence/checkout/map.svg) |
| [**Sign in with OAuth**](sequence/oauth/) | Authorization code flow with PKCE | [`map.json`](sequence/oauth/map.json) · [`map.html`](sequence/oauth/map.html) · [`map.svg`](sequence/oauth/map.svg) |
| [**Payment with retries**](sequence/payment-retry/) | The provider is down: retry with backoff, then fail safely | [`map.json`](sequence/payment-retry/map.json) · [`map.html`](sequence/payment-retry/map.html) · [`map.svg`](sequence/payment-retry/map.svg) |

## Workflow

| map | what it shows | files |
| --- | --- | --- |
| [**CI/CD pipeline**](workflow/ci/) | From push to production | [`map.json`](workflow/ci/map.json) · [`map.html`](workflow/ci/map.html) · [`map.svg`](workflow/ci/map.svg) |
| [**Incident response**](workflow/incident/) | From alert to postmortem | [`map.json`](workflow/incident/map.json) · [`map.html`](workflow/incident/map.html) · [`map.svg`](workflow/incident/map.svg) |
| [**Release process**](workflow/release/) |  | [`map.json`](workflow/release/map.json) · [`map.html`](workflow/release/map.html) · [`map.svg`](workflow/release/map.svg) |

## Lifecycle

| map | what it shows | files |
| --- | --- | --- |
| [**Background job**](lifecycle/job/) | States of one queued job | [`map.json`](lifecycle/job/map.json) · [`map.html`](lifecycle/job/map.html) · [`map.svg`](lifecycle/job/map.svg) |
| [**Payment**](lifecycle/payment/) | States of one card payment | [`map.json`](lifecycle/payment/map.json) · [`map.html`](lifecycle/payment/map.html) · [`map.svg`](lifecycle/payment/map.svg) |
| [**Pull request**](lifecycle/pull-request/) | From draft to merged | [`map.json`](lifecycle/pull-request/map.json) · [`map.html`](lifecycle/pull-request/map.html) · [`map.svg`](lifecycle/pull-request/map.svg) |

## Dataflow

| map | what it shows | files |
| --- | --- | --- |
| [**Clickstream pipeline**](dataflow/clickstream/) | Browser events to the warehouse | [`map.json`](dataflow/clickstream/map.json) · [`map.html`](dataflow/clickstream/map.html) · [`map.svg`](dataflow/clickstream/map.svg) |
| [**RAG pipeline**](dataflow/rag/) | Documents in, grounded answers out | [`map.json`](dataflow/rag/map.json) · [`map.html`](dataflow/rag/map.html) · [`map.svg`](dataflow/rag/map.svg) |

## Graph

| map | what it shows | files |
| --- | --- | --- |
| [**Payments knowledge base**](graph/knowledge-base/) | Who owns what, and where it is written down | [`map.json`](graph/knowledge-base/map.json) · [`map.html`](graph/knowledge-base/map.html) · [`map.svg`](graph/knowledge-base/map.svg) |

## Mindmap

| map | what it shows | files |
| --- | --- | --- |
| [**Engineering onboarding**](mindmap/onboarding/) | Everything a new engineer needs in week one | [`map.json`](mindmap/onboarding/map.json) · [`map.html`](mindmap/onboarding/map.html) · [`map.svg`](mindmap/onboarding/map.svg) |
