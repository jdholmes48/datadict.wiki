
<img width="1280" height="320" alt="datadict-banner" src="https://github.com/user-attachments/assets/1b988f95-1b71-4821-bf1f-1a72ea4ed583" />

# Welcome to the datadict wiki

**datadict generates a data dictionary of your persistence model at build time.**

Your code already knows what your data looks like. datadict reads your Java entity classes while they compile and documents every collection, field, type, constraint, index and relationship, using your own Javadoc as the descriptions. Because it runs on every build, the documentation never drifts out of date.

Think of it as [springdoc-openapi](https://springdoc.org), but for your data model instead of your API.

## Why a data dictionary?

A good data dictionary answers the questions teams ask every day:

- **What does this field mean?** One place to look, instead of tribal knowledge.
- **Who owns it?** Clear ownership for every entity and field.
- **Does it hold personal data?** PII is marked where it lives.
- **Will this change break something?** Renames, removals and type changes are visible.

The problem is that data models change every sprint, so hand-written dictionaries go stale. datadict keeps it in the code.

## Project status

🚧 **Early development.** Phase 1 (compile-time generation with the MongoDB dialect) is complete. Phase 2 (Spring Boot starter, browser UI and the first release, 0.1.0) is in progress.

| Milestone | Scope | Status |
| --- | --- | --- |
| 0.1 | Compile-time generation, MongoDB dialect, secure UI and REST API, first Maven Central release | In progress |
| 0.2 | Maven plugin that fails CI on breaking schema changes; drift detection against the live database | Planned |
| 0.3 | MCP server so AI coding agents can query the data model | Planned |
| 1.0 | JPA dialect, documentation site | Planned |

## Using this wiki

- [[Getting Started]]: add datadict to a Spring Boot project
- [[Configuration]]: every `datadict.*` property
- [[Annotations]]: `@DataField` and `@DataEntity`
- [[Architecture]]: ports and adapters, and how dialects work
- [[Security]]: view levels, authentication and the threat model
- [[Roadmap]]: what's coming and why
- [[Contributing]]: building, testing and opening a pull request

Design decisions are recorded as ADRs in the repository under [`docs/adr`](https://github.com/jdholmes48/datadict/tree/main/docs/adr).

## Get involved

- ⭐ Star the [repository](https://github.com/jdholmes48/datadict) to follow along
- 💡 Ideas and questions are welcome in [Issues](https://github.com/jdholmes48/datadict/issues)
- 🔒 Report security problems privately; see [SECURITY.md](https://github.com/jdholmes48/datadict/blob/main/SECURITY.md)

datadict is licensed under the [Apache License 2.0](https://github.com/jdholmes48/datadict/blob/main/LICENSE).
