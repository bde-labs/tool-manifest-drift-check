# tool-manifest-drift-check

Detect when an MCP server quietly changes its tool definitions, schemas, or safety hints after you pinned them.

[![Checks](https://github.com/bde-labs/tool-manifest-drift-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/tool-manifest-drift-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

## Quickstart

```sh
# Run once without installing
uvx --from git+https://github.com/bde-labs/tool-manifest-drift-check tool-manifest-drift-check pinned.json current.json

# Or install the command
pipx install git+https://github.com/bde-labs/tool-manifest-drift-check

# Or run from a clone
git clone https://github.com/bde-labs/tool-manifest-drift-check.git && cd tool-manifest-drift-check
python3 -B -m tool_manifest_drift_check samples/pinned.json samples/same.json
bash check    # unit tests plus the sample runs
```

Exit 0:

```console
$ python3 -B -m tool_manifest_drift_check samples/pinned.json samples/same.json
summary: 0 findings, 0 warnings (3 pinned tools, 3 current tools)
```

Exit 1:

```console
$ python3 -B -m tool_manifest_drift_check samples/pinned.json samples/drift.json
removed: note_list
added: note_export
changed: note_read fields=title,description,other
changed: note_write fields=inputSchema
annotation-changed: note_read readOnlyHint: true -> false
annotation-changed: note_write destructiveHint: true -> false
summary: 6 findings, 0 warnings (3 pinned tools, 3 current tools)
```

## Details

Compare offline MCP tools/list JSON snapshots from this directory:

```sh
python3 -B -m tool_manifest_drift_check [--strict] PINNED CURRENT
```

Snapshots must contain the complete tools list. A result with a `nextCursor` field is rejected, including an empty or null value. Collect all pages and save an aggregated `tools` array without that field before comparing. The tool cannot verify that an externally aggregated list is complete. The samples are synthetic only. Canonical JSON (sorted keys, no spaces) is this tool's own choice; the MCP spec defines none. The four hint defaults are the MCP 2026-07-28 defaults. This detects metadata changes only, not changed server behavior behind an unchanged definition. It does not scan description text for injection; `agent-file-scan` does that. The study's scanner `mcpvenom` and the third-party pinning tool `mcp-scan` were not opened or compared.

Fractional or exponent-form tool metadata numbers that overflow, underflow, or lose decimal digits when converted to a float are rejected as invalid input. Integer tokens retain their exact value.

For 2020-12 object schemas with simple `allOf` composition, `unevaluatedProperties: false` can also suppress the open-schema warning. Schemas with other property applicators or an unknown dialect are treated conservatively.

Exit codes: 0 for no findings (warnings are allowed), 1 for findings, and 2 for input or command-line errors. The tool reads files only and never connects to a server.

## Contributing

Report bugs and false positives at https://github.com/bde-labs/tool-manifest-drift-check/issues. Ask questions and propose rules at https://github.com/bde-labs/tool-manifest-drift-check/discussions. Run `bash check` before you open a pull request.
