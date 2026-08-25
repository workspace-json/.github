# workspace-json — historical namespace

**Active development has moved to [`github.com/workspacejson`](https://github.com/workspacejson).**

This organization is retained so existing URLs, npm publication provenance,
archived hackathon submissions and historical release tags keep resolving. **No
new canonical development happens here.**

## Current canonical repositories

| Repository | Owns |
| --- | --- |
| [`workspacejson/standard`](https://github.com/workspacejson/standard) | Specification, JSON Schema, deterministic reference behaviour, conformance fixtures, ADRs, governance |
| [`workspacejson/cli`](https://github.com/workspacejson/cli) | Neutral producer — scans a repository and generates `.agents/workspace.json` |
| [`workspacejson/integrations`](https://github.com/workspacejson/integrations) | MCP, Codex, CI and other host-specific consumers and adapters |
| [workspacejson.dev](https://workspacejson.dev) | Assembled public documentation |

Start there: [`github.com/workspacejson`](https://github.com/workspacejson)

## What remains here, and why

| Repository | Status |
| --- | --- |
| [`agents-audit`](https://github.com/workspace-json/agents-audit) | **npm publication provenance.** `agents-audit` is still published from here. Canonical development of the producer moved to [`workspacejson/cli`](https://github.com/workspacejson/cli), which publishes `@workspacejson/cli` with the same command surface. |
| [`codex-mcp`](https://github.com/workspace-json/codex-mcp) | **npm publication authority** for `@workspacejson/codex-mcp`, and the preserved OpenAI Build Week submission state. Development is migrating to [`workspacejson/integrations`](https://github.com/workspacejson/integrations); publication has not cut over. |
| [`billfold`](https://github.com/workspace-json/billfold) | Public demonstration fixture for the Codex integration. |
| [`spec`](https://github.com/workspace-json/spec) *(archived)* | Superseded by [`workspacejson/standard`](https://github.com/workspacejson/standard). Retained for release history and old URLs. |
| [`agents-workspace`](https://github.com/workspace-json/agents-workspace) *(archived)* | Superseded reference samples. |

Publication provenance is deliberately separated from canonical authority here.
A repository is not an npm package owner — npm accounts and maintainers own
packages, repositories merely hold publishing workflows — so the publication
rows above describe where a package is currently published *from*, not who owns
the standard.

## Terminology

Early material in this namespace refers to `agents.workspace.json` and to
`agents-audit` as the reference producer. The current artifact path is
`.agents/workspace.json` and the current neutral producer is `@workspacejson/cli`.
Both older forms are kept where they document a past state.

## License

Apache-2.0. workspace.json is an independent open standard. It is not a product
of Vreko or Marcelle Labs.
