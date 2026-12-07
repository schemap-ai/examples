# schemap examples

24 example maps made with [schemap](https://schemap.marlonmartin.com), the interactive maps of any system that your coding agent writes.

Each example has its own folder, `<kind>/<name>/`, with three files.

- `map.json` is the map. It validates against [`schemap.schema.json`](schemap.schema.json).
- `map.html` is the offline interactive map. Download it and open it in a browser to select cards, trace paths and play the flow.
- `map.svg` is the static image for markdown.

Maps linked to APIs keep their specs in the same folder (OpenAPI 3, Swagger 2, GraphQL and `.proto`). `architecture/shop-api/trace.json` is a recorded OpenTelemetry request to replay on that map.

```bash
schemap deliver architecture/shop-api/map.json --embed none                                     # rebuild map.html and map.svg
schemap deliver architecture/shop-api/map.json --embed none --trace architecture/shop-api/trace.json  # replay the trace
```

## Architecture

| map | files |
| --- | --- |
| [<img src="architecture/ai-platform/map.svg" width="360" alt="Assistant platform">](architecture/ai-platform/map.html)<br>**Assistant platform** | [`map.json`](architecture/ai-platform/map.json) · [`map.html`](architecture/ai-platform/map.html) · [`map.svg`](architecture/ai-platform/map.svg) |
| [<img src="architecture/k8s/map.svg" width="360" alt="Kubernetes cluster">](architecture/k8s/map.html)<br>**Kubernetes cluster** | [`map.json`](architecture/k8s/map.json) · [`map.html`](architecture/k8s/map.html) · [`map.svg`](architecture/k8s/map.svg) |
| [<img src="architecture/marketplace/map.svg" width="360" alt="Marketplace">](architecture/marketplace/map.html)<br>**Marketplace** | [`map.json`](architecture/marketplace/map.json) · [`map.html`](architecture/marketplace/map.html) · [`map.svg`](architecture/marketplace/map.svg)<br>also [`marketplace`](architecture/marketplace/marketplace) |
| [<img src="architecture/orders-grpc/map.svg" width="360" alt="Orders over gRPC">](architecture/orders-grpc/map.html)<br>**Orders over gRPC** | [`map.json`](architecture/orders-grpc/map.json) · [`map.html`](architecture/orders-grpc/map.html) · [`map.svg`](architecture/orders-grpc/map.svg)<br>also [`grpc`](architecture/orders-grpc/grpc) |
| [<img src="architecture/schemap/map.svg" width="360" alt="schemap monorepo">](architecture/schemap/map.html)<br>**schemap monorepo** | [`map.json`](architecture/schemap/map.json) · [`map.html`](architecture/schemap/map.html) · [`map.svg`](architecture/schemap/map.svg) |
| [<img src="architecture/shop/map.svg" width="360" alt="Shop database">](architecture/shop/map.html)<br>**Shop database** | [`map.json`](architecture/shop/map.json) · [`map.html`](architecture/shop/map.html) · [`map.svg`](architecture/shop/map.svg) |
| [<img src="architecture/shop-api/map.svg" width="360" alt="Shop API">](architecture/shop-api/map.html)<br>**Shop API** | [`map.json`](architecture/shop-api/map.json) · [`map.html`](architecture/shop-api/map.html) · [`map.svg`](architecture/shop-api/map.svg)<br>also [`shop-api.openapi.yaml`](architecture/shop-api/shop-api.openapi.yaml), [`trace.json`](architecture/shop-api/trace.json) |
| [<img src="architecture/storefront-graphql/map.svg" width="360" alt="Storefront graph">](architecture/storefront-graphql/map.html)<br>**Storefront graph** | [`map.json`](architecture/storefront-graphql/map.json) · [`map.html`](architecture/storefront-graphql/map.html) · [`map.svg`](architecture/storefront-graphql/map.svg)<br>also [`storefront.graphql`](architecture/storefront-graphql/storefront.graphql) |
| [<img src="architecture/users-api/map.svg" width="360" alt="Users API">](architecture/users-api/map.html)<br>**Users API** | [`map.json`](architecture/users-api/map.json) · [`map.html`](architecture/users-api/map.html) · [`map.svg`](architecture/users-api/map.svg)<br>also [`users-api.openapi.yaml`](architecture/users-api/users-api.openapi.yaml) |
| [<img src="architecture/web-app/map.svg" width="360" alt="Bookshop">](architecture/web-app/map.html)<br>**Bookshop** | [`map.json`](architecture/web-app/map.json) · [`map.html`](architecture/web-app/map.html) · [`map.svg`](architecture/web-app/map.svg) |

## Sequence

| map | files |
| --- | --- |
| [<img src="sequence/chat/map.svg" width="360" alt="Realtime chat message">](sequence/chat/map.html)<br>**Realtime chat message** | [`map.json`](sequence/chat/map.json) · [`map.html`](sequence/chat/map.html) · [`map.svg`](sequence/chat/map.svg) |
| [<img src="sequence/checkout/map.svg" width="360" alt="Checkout request">](sequence/checkout/map.html)<br>**Checkout request** | [`map.json`](sequence/checkout/map.json) · [`map.html`](sequence/checkout/map.html) · [`map.svg`](sequence/checkout/map.svg) |
| [<img src="sequence/oauth/map.svg" width="360" alt="Sign in with OAuth">](sequence/oauth/map.html)<br>**Sign in with OAuth** | [`map.json`](sequence/oauth/map.json) · [`map.html`](sequence/oauth/map.html) · [`map.svg`](sequence/oauth/map.svg) |
| [<img src="sequence/payment-retry/map.svg" width="360" alt="Payment with retries">](sequence/payment-retry/map.html)<br>**Payment with retries** | [`map.json`](sequence/payment-retry/map.json) · [`map.html`](sequence/payment-retry/map.html) · [`map.svg`](sequence/payment-retry/map.svg) |

## Workflow

| map | files |
| --- | --- |
| [<img src="workflow/ci/map.svg" width="360" alt="CI/CD pipeline">](workflow/ci/map.html)<br>**CI/CD pipeline** | [`map.json`](workflow/ci/map.json) · [`map.html`](workflow/ci/map.html) · [`map.svg`](workflow/ci/map.svg) |
| [<img src="workflow/incident/map.svg" width="360" alt="Incident response">](workflow/incident/map.html)<br>**Incident response** | [`map.json`](workflow/incident/map.json) · [`map.html`](workflow/incident/map.html) · [`map.svg`](workflow/incident/map.svg) |
| [<img src="workflow/release/map.svg" width="360" alt="Release process">](workflow/release/map.html)<br>**Release process** | [`map.json`](workflow/release/map.json) · [`map.html`](workflow/release/map.html) · [`map.svg`](workflow/release/map.svg) |

## Lifecycle

| map | files |
| --- | --- |
| [<img src="lifecycle/job/map.svg" width="360" alt="Background job">](lifecycle/job/map.html)<br>**Background job** | [`map.json`](lifecycle/job/map.json) · [`map.html`](lifecycle/job/map.html) · [`map.svg`](lifecycle/job/map.svg) |
| [<img src="lifecycle/payment/map.svg" width="360" alt="Payment">](lifecycle/payment/map.html)<br>**Payment** | [`map.json`](lifecycle/payment/map.json) · [`map.html`](lifecycle/payment/map.html) · [`map.svg`](lifecycle/payment/map.svg) |
| [<img src="lifecycle/pull-request/map.svg" width="360" alt="Pull request">](lifecycle/pull-request/map.html)<br>**Pull request** | [`map.json`](lifecycle/pull-request/map.json) · [`map.html`](lifecycle/pull-request/map.html) · [`map.svg`](lifecycle/pull-request/map.svg) |

## Dataflow

| map | files |
| --- | --- |
| [<img src="dataflow/clickstream/map.svg" width="360" alt="Clickstream pipeline">](dataflow/clickstream/map.html)<br>**Clickstream pipeline** | [`map.json`](dataflow/clickstream/map.json) · [`map.html`](dataflow/clickstream/map.html) · [`map.svg`](dataflow/clickstream/map.svg) |
| [<img src="dataflow/rag/map.svg" width="360" alt="RAG pipeline">](dataflow/rag/map.html)<br>**RAG pipeline** | [`map.json`](dataflow/rag/map.json) · [`map.html`](dataflow/rag/map.html) · [`map.svg`](dataflow/rag/map.svg) |

## Graph

| map | files |
| --- | --- |
| [<img src="graph/knowledge-base/map.svg" width="360" alt="Payments knowledge base">](graph/knowledge-base/map.html)<br>**Payments knowledge base** | [`map.json`](graph/knowledge-base/map.json) · [`map.html`](graph/knowledge-base/map.html) · [`map.svg`](graph/knowledge-base/map.svg) |

## Mindmap

| map | files |
| --- | --- |
| [<img src="mindmap/onboarding/map.svg" width="360" alt="Engineering onboarding">](mindmap/onboarding/map.html)<br>**Engineering onboarding** | [`map.json`](mindmap/onboarding/map.json) · [`map.html`](mindmap/onboarding/map.html) · [`map.svg`](mindmap/onboarding/map.svg) |
