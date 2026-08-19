# Praxis Core Internals

Core Internals documents the code that interprets intent and writes repositories. It does not describe the generated application's runtime except where that boundary is necessary to explain composition.

```mermaid
flowchart TD
    CLI[cli/command] --> Workflow[workflow/runCreate]
    Workflow --> Config[config schema and prompts]
    Config --> Resolver[config/resolver]
    Resolver --> Manifests[templates/*/manifest.json]
    Manifests --> Composer[composer/compose]
    Composer --> Output[generated repository]
    Tests[contract and matrix tests] --> CLI
    Tests --> Resolver
    Tests --> Composer
```

## Reading order

1. [[Architecture|System architecture]] for repository and trust boundaries.
2. [[Repository-Map|Repository map]] for ownership.
3. [[Code-Architecture|Code architecture]] for typed abstractions and dependency direction.
4. [[Generation-Pipeline|Generation pipeline]] for execution order and failure behavior.
5. [[Manifest-System|Manifest system]] for overlays, selectors, packages, environment, and patches.
6. [[UI-Templates|UI templates]] for the separately generated visual-template artifacts.
7. [[Testing|Testing]] for evidence requirements.

## Core invariants

- Configuration is validated before module resolution.
- Module order is deterministic.
- Manifest paths cannot escape approved template or staging roots.
- Composition writes to a sibling staging directory and never leaves a partial destination.
- Package/script conflicts fail rather than silently selecting a winner.
- Generated outputs do not import Praxis at runtime.
- Requested and resolved Pro capabilities remain separately recorded.

## Authoritative entry points

- CLI parser: [`cli/src/cli/command.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/cli/command.ts)
- Workflow: [`cli/src/workflow/runCreate.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/workflow/runCreate.ts)
- Schema: [`cli/src/config/schema.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/config/schema.ts)
- Resolver: [`cli/src/config/resolver.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/config/resolver.ts)
- Pro closure: [`cli/src/config/pro.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/config/pro.ts)
- Composer: [`cli/src/composer/compose.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/composer/compose.ts)
- Manifest types: [`cli/src/composer/manifest.ts`](https://github.com/sidhxntt/Praxis/blob/main/cli/src/composer/manifest.ts)

For generated runtime behavior, continue to [[Template-Architecture|Praxis Template Architecture]].
