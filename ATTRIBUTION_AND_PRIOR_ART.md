# Attribution and Prior Art

`prompt-lint` is released under the [MIT License](LICENSE) by Amarel Taylor Scott.

## Security & Template-Linting Prior Art

- **OWASP Top 10 for LLM Applications (LLM01: Prompt Injection)**: Heuristic injection phrase detection draws on publicly documented prompt-override and role-hijack patterns cataloged by the OWASP GenAI Security Project and Simon Willison's prompt-injection writeups.
- **Static Template Verification**: Inspired by classic string-format validators and linters (`ruff`, `eslint`, `jinja2` syntax checkers), distilled into a pure-stdlib single-file prompt linter with structured JSON diagnostics.

## Licensing

All code and documentation in this repository are original MIT-licensed work with zero runtime dependencies.
