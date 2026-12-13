# codesift

A dependency-free Python linter for Python, JavaScript, TypeScript, and generic text files. Run it across a repository or limit findings to changed lines in a commit or pull request.

## See it run

![codesift check output on the example file, with rule IDs, source snippets and fix hints](docs/images/check-output.png)

1. **Finding:** each issue shows line:column, severity, rule ID and message, then the source line with a caret.
2. **Hint:** many rules add a one-line suggestion for how to fix the issue.
3. **Fixable:** `[fixable]` marks findings that `--fix` can rewrite safely.
4. **Summary:** counts by severity; the exit code is 1 because errors were found.

![codesift check --changed reporting only the newly added lines](docs/images/changed-lines.png)

1. **Whole file:** the committed example file alone has 32 findings.
2. **Changed lines only:** `--changed` reports the mutable default in the new `fetch_all()`.
3. **Same filter:** the `== None` check is reported because it is on an added line.
4. **Result:** 3 findings, all on the 8 added lines.

![codesift check --fix-diff printing the safe fixes as a unified diff](docs/images/fix-diff.png)

1. **Unused imports:** removed by the fix.
2. **Not auto-fixed:** the mutable default is reported by `check` but left unchanged here, since PY003 has no automatic fix.
3. **Rewrite:** `== None` becomes `is None`.
4. **Debugger call:** `breakpoint()` is replaced with `pass`.

Reproduce: copy `examples/buggy.py` into a new Git repository (the repo's own config excludes `examples/`) and run `codesift check buggy.py`, `codesift check --fix-diff buggy.py`, and, after committing it and appending a function, `codesift check --changed`.

## How it works

The [engine](src/codesift/engine.py) discovers files using Git ignore rules, runs registered checks, and filters findings against the selected diff and baseline. Python checks use the AST. JavaScript and TypeScript checks use lexical rules that account for strings and comments. Findings can carry edits for safe fixes or be emitted as text, JSON, SARIF, or GitHub annotations. Baseline findings are matched by content fingerprint so they survive unrelated line movement.

## Use it

Use Python 3.11+ and Git.

```bash
python3 -m pip install git+https://github.com/RyGuy108/codesift
codesift check
codesift check --changed origin/main
codesift check --fix-diff
```

Run the `codesift` commands from the repository you want to check. `codesift init` writes inferred style settings to `.codesift.toml`. Add `--github` to generate a workflow or `--hook` to install a Git hook. The staged check filters by staged lines but reads the corresponding working-tree files, so finish staging edits before using it. The [GitHub action](action.yml) can annotate changed lines, update a PR summary, suggest available fixes, and upload SARIF.

Use `codesift rules` to list checks or `codesift check --help` for output formats, rule selection, and fix options. The [test suite](tests) includes rules, fixes, and GitHub reporting against a mock API. [MIT license](LICENSE).
