# mcp-authz-check

A CLI that checks a remote MCP server's authorization implementation from the outside and explains how to fix failures.

- Requirements: `docs/requirements.md` (Japanese). Treat it as the source of truth for scope and check IDs (A01–A12).
- Priority: implement P1 checks first (A01–A05, A10, A11, A12). P2 (A06–A09) comes later.
- Stack: TypeScript, Node.js 22+, distributed via npm. Do not target Deno. Keep dependencies minimal.
- Safety: only send read-only, harmless requests. Never call tools on the target server. Max 20 requests per run, max 5 redirects.
- Each check is an independent module returning one of `pass | warn | fail | inconclusive`, with severity, spec reference URL, and remediation text (en + ja).
- Every check must have tests against mock servers covering both passing and failing behavior.
- Target MCP spec revision: 2026-07-28.
