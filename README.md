# mcp-authz-check

> Status: work in progress. Not yet published to npm.

Check a remote MCP server's authorization from the outside — and learn how to fix what's wrong.

`mcp-authz-check` sends a small number of harmless, read-only requests to an MCP server and verifies that it behaves as an OAuth protected resource as required by the [MCP Authorization specification](https://modelcontextprotocol.io/specification/latest/basic/authorization): `401` with `WWW-Authenticate`, Protected Resource Metadata (RFC 9728), a canonical `resource` identifier, rejection of invalid tokens, and more.

For every failure it explains **why it matters** and **how to fix it**, including setup hints for common authorization servers (Auth0, Keycloak, Microsoft Entra ID).

## Usage (planned)

```sh
npx mcp-authz-check https://example.com/mcp
```

| Option | Description |
| --- | --- |
| `--format json` | Machine-readable output |
| `--verbose` | Show requests and responses |
| `--fail-on warning` | Exit with 1 on warnings too |
| `--spec-version <date>` | Check against an older MCP spec revision |
| `--lang ja` | Japanese output |
| `--no-color` | Disable colors |

Exit codes: `0` all passed, `1` failures found, `2` execution error.

## How this differs from other tools

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) is an interactive debugging tool; it does not judge compliance.
- [@modelcontextprotocol/conformance](https://github.com/modelcontextprotocol/conformance) tests MCP clients and authorization servers. `mcp-authz-check` focuses on the **MCP server as a resource server**, and on remediation guidance.

## Docs

- [Requirements (Japanese)](docs/requirements.md)
- [Design for the first release (Japanese)](docs/design.md)

## License

TBD (MIT or Apache-2.0)
