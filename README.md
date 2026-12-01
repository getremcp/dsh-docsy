# Docsy for DeepSeek Harness

[![npm](https://img.shields.io/npm/v/@remcp/dsh-docsy?color=cb3837)](https://www.npmjs.com/package/@remcp/dsh-docsy)
[![CI](https://github.com/getremcp/dsh-docsy/actions/workflows/ci.yml/badge.svg)](https://github.com/getremcp/dsh-docsy/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Version-aware developer documentation with links to the original publisher sources, straight from [Docsy](https://docsy.remcp.site).

## Quick start

```sh
dsh plugin --profile web add @remcp/dsh-docsy
```

Replace `web` with your profile name if it differs. No account, API key, or sign-in is required — the plugin uses Docsy's anonymous public endpoint.

## Tools

| Tool | Use it for |
|---|---|
| `resolve-library-id` | Match a framework, package, or SDK name to its documentation ID |
| `list-library-versions` | See which releases are indexed for a library |
| `query-docs` | Read focused excerpts with source links for one library and version |
| `search` | Search the public documentation index |
| `fetch` | Open a returned result by ID or a verified publisher page |

## How it connects

| Setting | Value |
|---|---|
| Server name | `docsy` |
| Transport | Streamable HTTP |
| Endpoint | `https://docsy.remcp.site/mcp/public` |
| Authorization | none (public evaluator) |

Nothing is registered twice: if a `docsy` server already exists, for example from the MCP Connector marketplace, the plugin stays inactive instead of creating a duplicate.

## Limits

- 20 MCP HTTP requests per minute per IP.
- Public documentation corpus only; private libraries and account policies are unavailable.
- Answers cite sources and are not a substitute for reading the linked upstream page.

## Links

- Website: <https://docsy.remcp.site>
- SDK and CLI: <https://github.com/getremcp/docsy>
- Issues: <https://github.com/getremcp/dsh-docsy/issues>

## Releasing

See [RELEASING.md](RELEASING.md). Releases are published by GitHub Actions with npm trusted publishing and provenance.

## License

MIT
