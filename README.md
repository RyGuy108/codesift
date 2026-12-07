# codesift

A dependency-free Python linter for Python, JavaScript, TypeScript, and generic text files. Run it across a repository or limit findings to changed lines in a commit or pull request.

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
