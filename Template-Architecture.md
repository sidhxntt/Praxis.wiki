# Praxis Template Architecture

Template Architecture documents the repositories Praxis produces: file ownership, framework entry points, request flow, dependency construction, capability integration, process lifecycle, infrastructure topology, and the agent foundation every backend carries.

```mermaid
flowchart LR
    Config[praxis.config.json] --> Modules[resolved template modules]
    Modules --> Files[framework-native source on the layout contract]
    Modules --> Runtime[dependency and lifecycle wiring]
    Modules --> Compose[Docker Compose, server stacks]
    Modules --> K8s[Kubernetes when selected]
    Modules --> TF[Terraform when selected]
    Modules --> Record[praxis.architecture.json and agent files]
```

## Architecture first

- [[Backend layout contract|Layout-Contract]]: the layers, rules, anchors and shared conventions every server stack follows.
- [[Project shapes and deploy targets|Project-Shapes]]: frontend, backend and full-stack, and how Vercel, Netlify, Railway, Render and Docker attach.
- [[Agent foundation|Agent-Foundation]]: the architecture record, generators, `verify`, enforcement, `sync`, `explain`, `status` and MCP.

## Server backends

- [[Server backends|Server-Backends]]: what the three stacks share and where they differ
- [[Express architecture|Express-Architecture]] (the reference implementation)
- [[Django/DRF architecture|Django-Architecture]]
- [[Go/Gin architecture|Gin-Architecture]]
- [[Capabilities per stack and platform|Capability-Architecture]]
- [[Docker Compose|Compose-Architecture]], [[Kubernetes|Kubernetes-Architecture]], [[Terraform|Terraform-Architecture]]

Every server backend has PostgreSQL, the production baseline and a local Compose topology. Selected capabilities add stack-specific code and may add Compose, Kubernetes or Terraform resources. Terraform requires a chosen cloud.

## Serverless backends

- [[Serverless architecture (Convex, Supabase)|Serverless-Architecture]]

Serverless projects follow the same conventions (contracts, typed config, one error envelope, tests, environments, CI, agent files, enforcement) in the folders the platform dictates.

## Frontends and full-stack

- [[Frontend architecture|Standard-Frontend-Architecture]]: Next.js, Vite React, Vue, Astro and Angular, the production baseline, heroes
- [[Full-stack workspace architecture|Fullstack-Architecture]]

## Working safely

Use the [[extension guide|Extending-Generated-Projects]] and the [[CLI commands|CLI-Commands]] when modifying an output. Agents changing templates must start with the [[Template Agent Guide|Template-Agent-Guide]] and load the bounded context returned by `scripts/resolve-template-context.mjs`.

## Generator boundary

Template modules are selected and composed by Praxis Core, but the output runs without Praxis. To understand selection or patch mechanics, use [[Core Internals|Core-Internals]]; to understand runtime behavior, remain in this domain.
