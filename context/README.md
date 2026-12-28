# Context map

Paths in the JSON files are relative to the workspace root.

| File | Format and contents |
| --- | --- |
| [scope.json](scope.json) | Object with `codebases[]`: repository directory, branch, revision and selected files |
| [entries.json](entries.json) | Document array: `id`, `path`, `dimensions`, `description`, `written_for_engagement`, `level`, `visibility`, and `sources[]` with `path` and `location` |
| [statements.json](statements.json) | Object with `version` and `files[]`; each file has `path` and `statements[]` containing `id`, `lines`, `quote`, and per-dimension `level` and `fails` |
| [severity-set.json](severity-set.json) | Ordered array with each tier's `identifier`, `display_name` and complete `body_markdown` |

Inventory dimensions are `tf`, `scope`, `known` and `severity`; `[]` denotes background. The statements file spells `tf` as `true_finding`. Descriptions identify documents; statement records carry engagement decisions.

Run these queries from the workspace root:

```sh
# Locate documents relevant to known status using Python's standard library.
python - <<'PY'
import json
entries = json.load(open('context/entries.json'))
print(json.dumps([e for e in entries if 'known' in e['dimensions']], indent=2))
PY

# Read a statement by ID; replace S187 with scope, known or true_finding
# to retrieve every statement for that dimension with all qualifications.
python - S187 <<'PY'
import json, sys
for file in json.load(open('context/statements.json'))['files']:
    for statement in file['statements']:
        if sys.argv[1] == statement['id'] or sys.argv[1] in statement['dimensions']:
            print(json.dumps({'path': file['path'], **statement}, indent=2))
PY
```

[Judging guidelines](judging-guidelines.md), [deduplication](deduplication-guidelines.md), [finding fields](finding-report-standard.md), [protocol documentation](AUDIT_ENGINE_FINAL_PAXOS.md), and the [report catalogue](reports.md) are linked from the [workspace starting point](../README.md).
