# schemap examples

Example maps made with [schemap](https://schemap.marlonmartin.com): interactive maps of any system, written by your coding agent. Each one is a `map.json` with the two files made from it: an offline interactive `.html` and a static `.svg`.

- Open a `.html` file in a browser to explore the map: select cards, trace paths, play the flow.
- Every `.json` validates against [`schemap.schema.json`](schemap.schema.json).
- API-linked maps read their specs from the folders beside them: `marketplace/` (OpenAPI 3, Swagger 2), `grpc/` (`.proto`), `shop-api.openapi.yaml`, `users-api.openapi.yaml` and `storefront.graphql`.
- `traces/shop-api.architecture.json` is a recorded OpenTelemetry request to replay on the shop API map: `schemap deliver shop-api.architecture.json --trace traces/shop-api.architecture.json`.

Rebuild any of them with the schemap CLI: `schemap deliver <map.json> --embed none`.

## Architecture

| map | files |
| --- | --- |
| [<img src="ai-platform.architecture.svg" width="360" alt="Assistant platform">](ai-platform.architecture.html)<br>**Assistant platform** | [`ai-platform.architecture.json`](ai-platform.architecture.json) · [`.html`](ai-platform.architecture.html) · [`.svg`](ai-platform.architecture.svg) |
| [<img src="k8s.architecture.svg" width="360" alt="Kubernetes cluster">](k8s.architecture.html)<br>**Kubernetes cluster** | [`k8s.architecture.json`](k8s.architecture.json) · [`.html`](k8s.architecture.html) · [`.svg`](k8s.architecture.svg) |
| [<img src="marketplace.architecture.svg" width="360" alt="Marketplace">](marketplace.architecture.html)<br>**Marketplace** | [`marketplace.architecture.json`](marketplace.architecture.json) · [`.html`](marketplace.architecture.html) · [`.svg`](marketplace.architecture.svg) |
| [<img src="orders-grpc.architecture.svg" width="360" alt="Orders over gRPC">](orders-grpc.architecture.html)<br>**Orders over gRPC** | [`orders-grpc.architecture.json`](orders-grpc.architecture.json) · [`.html`](orders-grpc.architecture.html) · [`.svg`](orders-grpc.architecture.svg) |
| [<img src="schemap.monorepo.svg" width="360" alt="schemap monorepo">](schemap.monorepo.html)<br>**schemap monorepo** | [`schemap.monorepo.json`](schemap.monorepo.json) · [`.html`](schemap.monorepo.html) · [`.svg`](schemap.monorepo.svg) |
| [<img src="shop-api.architecture.svg" width="360" alt="Shop API">](shop-api.architecture.html)<br>**Shop API** | [`shop-api.architecture.json`](shop-api.architecture.json) · [`.html`](shop-api.architecture.html) · [`.svg`](shop-api.architecture.svg) |
| [<img src="shop.database.svg" width="360" alt="Shop database">](shop.database.html)<br>**Shop database** | [`shop.database.json`](shop.database.json) · [`.html`](shop.database.html) · [`.svg`](shop.database.svg) |
| [<img src="storefront-graphql.architecture.svg" width="360" alt="Storefront graph">](storefront-graphql.architecture.html)<br>**Storefront graph** | [`storefront-graphql.architecture.json`](storefront-graphql.architecture.json) · [`.html`](storefront-graphql.architecture.html) · [`.svg`](storefront-graphql.architecture.svg) |
| [<img src="users-api.architecture.svg" width="360" alt="Users API">](users-api.architecture.html)<br>**Users API** | [`users-api.architecture.json`](users-api.architecture.json) · [`.html`](users-api.architecture.html) · [`.svg`](users-api.architecture.svg) |
| [<img src="web-app.architecture.svg" width="360" alt="Bookshop">](web-app.architecture.html)<br>**Bookshop** | [`web-app.architecture.json`](web-app.architecture.json) · [`.html`](web-app.architecture.html) · [`.svg`](web-app.architecture.svg) |

## Sequence

| map | files |
| --- | --- |
| [<img src="chat.sequence.svg" width="360" alt="Realtime chat message">](chat.sequence.html)<br>**Realtime chat message** | [`chat.sequence.json`](chat.sequence.json) · [`.html`](chat.sequence.html) · [`.svg`](chat.sequence.svg) |
| [<img src="checkout.sequence.svg" width="360" alt="Checkout request">](checkout.sequence.html)<br>**Checkout request** | [`checkout.sequence.json`](checkout.sequence.json) · [`.html`](checkout.sequence.html) · [`.svg`](checkout.sequence.svg) |
| [<img src="oauth.sequence.svg" width="360" alt="Sign in with OAuth">](oauth.sequence.html)<br>**Sign in with OAuth** | [`oauth.sequence.json`](oauth.sequence.json) · [`.html`](oauth.sequence.html) · [`.svg`](oauth.sequence.svg) |
| [<img src="payment-retry.sequence.svg" width="360" alt="Payment with retries">](payment-retry.sequence.html)<br>**Payment with retries** | [`payment-retry.sequence.json`](payment-retry.sequence.json) · [`.html`](payment-retry.sequence.html) · [`.svg`](payment-retry.sequence.svg) |

## Workflow

| map | files |
| --- | --- |
| [<img src="ci.workflow.svg" width="360" alt="CI/CD pipeline">](ci.workflow.html)<br>**CI/CD pipeline** | [`ci.workflow.json`](ci.workflow.json) · [`.html`](ci.workflow.html) · [`.svg`](ci.workflow.svg) |
| [<img src="incident.workflow.svg" width="360" alt="Incident response">](incident.workflow.html)<br>**Incident response** | [`incident.workflow.json`](incident.workflow.json) · [`.html`](incident.workflow.html) · [`.svg`](incident.workflow.svg) |
| [<img src="release.workflow.svg" width="360" alt="Release process">](release.workflow.html)<br>**Release process** | [`release.workflow.json`](release.workflow.json) · [`.html`](release.workflow.html) · [`.svg`](release.workflow.svg) |

## Lifecycle

| map | files |
| --- | --- |
| [<img src="job.lifecycle.svg" width="360" alt="Background job">](job.lifecycle.html)<br>**Background job** | [`job.lifecycle.json`](job.lifecycle.json) · [`.html`](job.lifecycle.html) · [`.svg`](job.lifecycle.svg) |
| [<img src="payment.lifecycle.svg" width="360" alt="Payment">](payment.lifecycle.html)<br>**Payment** | [`payment.lifecycle.json`](payment.lifecycle.json) · [`.html`](payment.lifecycle.html) · [`.svg`](payment.lifecycle.svg) |
| [<img src="pull-request.lifecycle.svg" width="360" alt="Pull request">](pull-request.lifecycle.html)<br>**Pull request** | [`pull-request.lifecycle.json`](pull-request.lifecycle.json) · [`.html`](pull-request.lifecycle.html) · [`.svg`](pull-request.lifecycle.svg) |

## Dataflow

| map | files |
| --- | --- |
| [<img src="clickstream.dataflow.svg" width="360" alt="Clickstream pipeline">](clickstream.dataflow.html)<br>**Clickstream pipeline** | [`clickstream.dataflow.json`](clickstream.dataflow.json) · [`.html`](clickstream.dataflow.html) · [`.svg`](clickstream.dataflow.svg) |
| [<img src="rag.dataflow.svg" width="360" alt="RAG pipeline">](rag.dataflow.html)<br>**RAG pipeline** | [`rag.dataflow.json`](rag.dataflow.json) · [`.html`](rag.dataflow.html) · [`.svg`](rag.dataflow.svg) |

## Graph

| map | files |
| --- | --- |
| [<img src="knowledge-base.graph.svg" width="360" alt="Payments knowledge base">](knowledge-base.graph.html)<br>**Payments knowledge base** | [`knowledge-base.graph.json`](knowledge-base.graph.json) · [`.html`](knowledge-base.graph.html) · [`.svg`](knowledge-base.graph.svg) |

## Mindmap

| map | files |
| --- | --- |
| [<img src="onboarding.mindmap.svg" width="360" alt="Engineering onboarding">](onboarding.mindmap.html)<br>**Engineering onboarding** | [`onboarding.mindmap.json`](onboarding.mindmap.json) · [`.html`](onboarding.mindmap.html) · [`.svg`](onboarding.mindmap.svg) |
