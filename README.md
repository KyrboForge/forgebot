# ForgeBot

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=alert_status)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=coverage)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)
[![Maintainability](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=sqale_rating)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)
[![Reliability](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)
[![Security](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=security_rating)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)
[![Duplicated Lines](https://sonarcloud.io/api/project_badges/measure?project=KyrboForge_forgebot&metric=duplicated_lines_density)](https://sonarcloud.io/dashboard?id=KyrboForge_forgebot)

> Plugin-first, self-hosted Git platform automation engine.

ForgeBot automates repository workflows using a provider-agnostic plugin architecture. The project is designed to work with GitHub first, while keeping the core independent from any specific Git platform to support future providers such as GitLab and Bitbucket.

## Goals

- Self-hosted first
- Plugin-first architecture
- Provider-agnostic core
- Strongly typed APIs
- File-first configuration
- Extensible automation platform

## Current Status

ForgeBot is currently under active development.

The foundation is being built before implementing production features such as GitHub App authentication, AI review and automerge.

## Documentation

Project documentation is available in the [`docs`](./docs) directory.

- 📖 [Documentation Index](./docs/README.md)
- 🏗️ [Project Context](./docs/PROJECT_CONTEXT.md)
- 🗺️ [Roadmap](./docs/ROADMAP.md)
- 📝 [Architecture Decision Records](./docs/adr/README.md)
- 🤖 [AI Context](./docs/AI_CONTEXT.md)
- [GitHub App setup](./docs/GITHUB_APP.md)
- [GitHub PR review publisher](./docs/REVIEW_PUBLISHER.md)
- [Review input contracts](./docs/REVIEW_INPUT.md)

## Project Structure
```mermaid
flowchart LR
    GitHub[GitHub Webhooks] --> Worker[apps/worker]
    Worker --> GitHubAdapter[@forgebot/github]
    GitHubAdapter --> Core[@forgebot/core]
    Core --> Plugins[ForgeBot Plugins]
    Plugins --> Repository[@forgebot/repository]
    Worker --> Config[@forgebot/config]
    Worker --> Jobs[@forgebot/jobs]
    Worker --> Logger[@forgebot/logger]
```
```text
apps/
  worker/

packages/
  core/
  config/
  github/
  jobs/
  logger/
  plugins/
  repository/
  testing/
```

## Development

Install dependencies:

```bash
bun install
```

Run the full project validation:

```bash
bun check
```

## License

License information will be added before the first public release.
