# qa-report
Public QA execution and requirements coverage summary.

## QA results: one file per Epic

Execution results live in `test-results/`, one CSV per Epic:

| Epic | File |
|---|---|
| F · Foundation | `test-results/F-Foundation.csv` |
| 1 · Event Setup | `test-results/1-Event-Setup.csv` |
| 3 · Core Sales | `test-results/3-Core-Sales.csv` |

Each file has two columns, `caseId,status`. Status is `Pass`, `Fail`, `Blocked`, or blank (no result yet).
Only test cases of that Epic may appear in its file, each once.

The dashboard reads all three files; **All epics** adds them up. When an Epic is selected,
its Execution card shows the file name as a link to the file in this repository.
If one file has an error, only that Epic shows the error and the others still load.

File names follow `<epicId>-<Epic name>.csv`, with spaces and other symbols turned into `-`.
