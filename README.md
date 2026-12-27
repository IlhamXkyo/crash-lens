# crash-lens

CLI log sifter that strips ANSI codes, timestamps, and build noise, clusters repeated stack traces, and produces compact failure diagnostics for terminal review or LLM prompts.

Zero runtime dependencies. Requires Node.js 18+.

## Install & Run

This package is not published on npm. Run from a local clone:

```bash
git clone https://github.com/IlhamXkyo/crash-lens.git
cd crash-lens
npm link
```

Or run directly:

```bash
npm test 2>&1 | node bin/crash-lens.js
```

## Quickstart

```bash
# Sift test runner output from stdin
npm test 2>&1 | crash-lens

# Render Markdown diagnostics from a saved CI log
crash-lens ci.log --format markdown

# Enforce a token budget and emit JSON
crash-lens build-failure.log --budget 1500 --format json --strict
```

## Supported Log Formats

- JavaScript / TypeScript: Node.js, Vitest, Jest, Mocha, Playwright stack traces.
- Python: tracebacks, pytest, unittest failures.
- Rust: compiler diagnostics (`error[E...]`) and panics.
- Go: runtime panics and `--- FAIL:` test output.
- General CI output: exit codes, Docker build errors, `npm ERR!`.

## Options

| Flag | Description |
| :--- | :--- |
| `-f, --format <type>` | Output format: `text` (default), `markdown`, or `json` |
| `-c, --context <num>` | Preceding breadcrumb lines per error (default: `3`) |
| `-b, --budget <num>` | Approximate token limit applied to error clusters |
| `-s, --strict` | Exit with code `1` if failures are detected, `0` if clean |
| `-v, --version` | Print version |
| `-h, --help` | Print help |

## Tests

```bash
npm test
```

## Limitations

- `--budget` trims clustered failure entries before rendering Markdown/JSON headers and wrappers, so final serialized output can slightly exceed the target budget.
- Token counts are heuristic estimates, not exact tokenizer outputs.
- Error extraction is regex-based and may miss heavily customized log formats or split multi-process interleaved output.

## License

MIT. See [LICENSE](LICENSE).
