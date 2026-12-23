# Projects

## [Valkyrie](https://github.com/deepakdinesh1123/valkyrie/tree/main)

A code execution and sandbox management engine that allows users to run code in multiple programming languages, with language and system dependencies. This engine also facilitates the creation of sandboxes, with integrated vscode server and essential services such as PostgreSQL and Redis, simplifying the setup of complex development environments.

## [DuckBeetle](https://github.com/deepakdinesh1123/duckbeetle)

A modernization of Zerodha's DungBeetle distributed SQL job server using DuckDB and DuckLake. Workers execute read-only reporting queries against PostgreSQL and MySQL through isolated DuckDB instances, stream results directly to S3-compatible object storage as Parquet files, and track table metadata and snapshots in PostgreSQL via DuckLake.

## [PReview](https://github.com/deepakdinesh1123/PReview)

A GitHub Action for spinning up ephemeral pull request preview environments on AWS Lambda MicroVMs. Labeling a PR with `preview` builds the repo's `Dockerfile` into a MicroVM image, runs it with automatic suspend/resume on idle, posts an authenticated preview link in the PR, redeploys on new pushes, and tears everything down when the label is removed or the PR closes.

## [Aegis](https://github.com/deepakdinesh1123/aegis)

An event-driven GitHub App built with Probot that monitors default-branch pull requests for merge conflicts and file overlaps between open PRs. Webhook events are enqueued to SQS and processed asynchronously by a worker backed by DynamoDB to avoid GitHub API rate limits and handle deferred mergeability checks, with OpenTofu templates included for self-hosting on AWS Lambda.

## [DuckGraph](https://github.com/deepakdinesh1123/duckgraph)

A Django library (`dj-duckgraph`) for adding analytics dashboards without running a dedicated OLAP database. It provides a Parquet serializer that exports partitioned Django model datasets to S3-compatible storage with access controls so queries can run directly in the browser via DuckDB-WASM.

## [Google Summer Of Code](https://summerofcode.withgoogle.com/archive/2022/projects/t8r1UJgj)

Worked with the Django organisation during Google Summer of Code 2022 to improve benchmarking in Django.

## [fastapi-asv](https://github.com/deepakdinesh1123/fastapi-asv)

A continuous performance benchmark suite for FastAPI modeled after `django/django-asv`, built with Airspeed Velocity (`asv`) and `uv`. Tracks routing dispatch, nested `Depends` chains, Pydantic v2 validation/serialization, OpenAPI generation, and cold import latency/memory across PRs and nightly CI runs, publishing results to [GitHub Pages](https://deepakdinesh1123.github.io/fastapi-asv/).

## [Alfred](https://github.com/deepakdinesh1123/alfred)

An MCP server to enhance your home-manager and nix-darwin config

## [Valhalla](https://github.com/deepakdinesh1123/valhalla)

Valhalla combines ChatGPT with Valkyrie to let you run code directly from your chats.
