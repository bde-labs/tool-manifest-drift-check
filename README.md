# Tool manifest drift check

Compare offline MCP tools/list JSON snapshots from this directory:

```sh
python3 -B -m tool_manifest_drift_check [--strict] PINNED CURRENT
```

Snapshots must contain the complete tools list. A result with a `nextCursor` field is rejected, including an empty or null value. Collect all pages and save an aggregated `tools` array without that field before comparing. The tool cannot verify that an externally aggregated list is complete. The samples are synthetic only. Canonical JSON (sorted keys, no spaces) is this tool's own choice; the MCP spec defines none. The four hint defaults are the MCP 2026-07-28 defaults. This detects metadata changes only, not changed server behavior behind an unchanged definition. It does not scan description text for injection; `agent-file-scan` does that. The study's scanner `mcpvenom` and the third-party pinning tool `mcp-scan` were not opened or compared.

Fractional or exponent-form tool metadata numbers that overflow, underflow, or lose decimal digits when converted to a float are rejected as invalid input. Integer tokens retain their exact value.

For 2020-12 object schemas with simple `allOf` composition, `unevaluatedProperties: false` can also suppress the open-schema warning. Schemas with other property applicators or an unknown dialect are treated conservatively.

Exit codes: 0 for no findings (warnings are allowed), 1 for findings, and 2 for input or command-line errors. The tool reads files only and never connects to a server.
