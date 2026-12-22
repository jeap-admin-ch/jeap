# Reusable Microservices

Ready-made **service templates**: each is a complete, deployable Spring Boot application
that you run as its own service. The common usage model is to **depend on the template,
then add specific configuration** (and, for some, plugin implementations). They have
different deployment scopes:

- **jEAP platform services** are installed once for the whole platform and provide shared
  platform capabilities.
- **jEAP microservices** are installed per system (business application).

For libraries you add inside your own service, see [Libraries](../libraries/index.md).

## jEAP platform services

| Service                                                                                                                                                   | Purpose                                                                                                                                                       | Source                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [jeap-deploymentlog-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-deploymentlog-service/)                     | Trace the deployments of microservices across stages.                                                                                                         | [GitHub](https://github.com/jeap-admin-ch/jeap-deploymentlog-service)           |
| [jeap-archrepo-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-archrepo-service/)                               | Centralized system for automatically managing and documenting the application architecture inventory.                                                         | [GitHub](https://github.com/jeap-admin-ch/jeap-archrepo-service)                |
| [jeap-message-contract-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-message-contract-service/)               | Manage messaging contracts used in compatibility checks upon deployment, similar to consumer-driven contract testing.                                         | [GitHub](https://github.com/jeap-admin-ch/jeap-message-contract-service)        |
| [jeap-reaction-observer-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-reaction-observer-service/)             | Record and aggregate triggers, actions, and reactions from events.                                                                                             | [GitHub](https://github.com/jeap-admin-ch/jeap-reaction-observer-service)       |
| [jeap-governance-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-governance-service/)                           | Quick overview of system and service compliance with defined policies. Extensible via plugin implementations.                                                 | [GitHub](https://github.com/jeap-admin-ch/jeap-governance-service)              |
| [jeap-bptest-orchestrator](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-bptest-orchestrator/)                         | Orchestrator for automated business process tests (the top of the test pyramid: testing the interaction of several applications).                             | [GitHub](https://github.com/jeap-admin-ch/jeap-bptest-orchestrator)             |
| [jeap-doc-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-doc-service/)                                         | Receive the documentation of systems, components and libraries, generate the documentation site from it and serve it.                                         | [GitHub](https://github.com/jeap-admin-ch/jeap-doc-service)                     |
| [jeap-context-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-context-service/) | Index the source code, documentation and configuration of Git repositories and make them searchable for AI agents over MCP (hybrid semantic and keyword search, code navigation). | [GitHub](https://github.com/jeap-admin-ch/jeap-context-service) |
| [jeap-mcp-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-mcp-service/) | MCP server for agentic development of jEAP applications: gives AI coding agents access to jEAP documentation, source-code examples and current platform versions. | [GitHub](https://github.com/jeap-admin-ch/jeap-mcp-service) |

## jEAP microservices

| Service                                                                                                                                                   | Purpose                                                                                                                                                       | Source                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [jeap-error-handling](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-error-handling/)                                   | Process faulty messages: retry for temporary issues, persistence and retry/handling for permanent errors.                                                     | [GitHub](https://github.com/jeap-admin-ch/jeap-error-handling)                  |
| [jeap-process-context-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-process-context-service/)                 | Store and retrieve context information for cross-service processes in an event-driven architecture (choreography over orchestration). Extensible via plugins. | [GitHub](https://github.com/jeap-admin-ch/jeap-process-context-service)         |
| [jeap-process-archive-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-process-archive-service/)                 | Archive artifacts pertaining to a process (for audit or business requirements). Extensible via plugins.                                                       | [GitHub](https://github.com/jeap-admin-ch/jeap-process-archive-service)         |
| [jeap-message-exchange-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-message-exchange-service/)               | Exchange incoming and outgoing messages with external parties via an HTTP-based messagebox API.                                                               | [GitHub](https://github.com/jeap-admin-ch/jeap-message-exchange-service)        |
| [jeap-opensearch-index-writer-service](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-opensearch-index-writer-service/) | Event-driven indexing of search items into OpenSearch.                                                                                                        | [GitHub](https://github.com/jeap-admin-ch/jeap-opensearch-index-writer-service) |

## Other reusable services and components

These reusable services and components support development or testing and are not part
of the two deployment-scope groups above.

| Building block                                                                                                                    | Purpose                                                                                                                           | Source                                                              |
|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| [jeap-oauth-mock-server](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-oauth-mock-server/)     | Configurable OAuth2/OpenID-Connect server for local development and testing.                                                      | [GitHub](https://github.com/jeap-admin-ch/jeap-oauth-mock-server)    |
| [jeap-bptestagent-api](https://jeap-admin-ch.github.io/docs/building-blocks/reusable-microservices/jeap-bptestagent-api/)         | TestAgent API used by the business-process-test orchestrator.                                                                     | [GitHub](https://github.com/jeap-admin-ch/jeap-bptestagent-api)     |

## Related

- [Libraries](../libraries/index.md) and [Spring Boot Starters](../spring-boot-starters/index.md) — what you add inside
  a service.
- [App Building Blocks](../index.md) — overview of all categories.
