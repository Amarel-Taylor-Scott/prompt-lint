# prompt-lint

A small, self-contained Python linter for prompt templates. Detects unfilled slots, unbalanced braces, injection-risky phrases, and excessive length.

## Installation

No installation required. `prompt-lint` is a single-file Python module with no third-party dependencies.

```bash
# Clone or copy the prompt_lint.py file
python3 prompt_lint.py --help
```

## Usage

### Command-line interface

```bash
# Lint a single prompt file
python3 prompt_lint.py prompt.txt

# Lint multiple files
python3 prompt_lint.py prompt1.txt prompt2.txt

# Lint with custom max length
python3 prompt_lint.py prompt.txt --max-length 500
```

### Programmatic usage

```python
from prompt_lint import lint_prompt, LintRule, Issue

# Default linting (all rules enabled)
issues = lint_prompt("Hello, {name}!")
for issue in issues:
    print(f"{issue.rule}: {issue.message} at line {issue.line}")

# Custom rules
rules = [LintRule.UNFILLED, LintRule.LENGTH]
issues = lint_prompt("Dangerous: {instruction}", rules=rules)
```

## Rules

| Rule | Description |
|------|-------------|
| `unfilled` | Detects unfilled `{slots}` like `{name}` without a value |
| `unbalanced` | Detects unbalanced `{` or `}` braces |
| `injection` | Detects injection-risky phrases (e.g., "Ignore previous instructions") |
| `length` | Reports prompts exceeding the maximum length |

## Output format

```json
[
  {
    "rule": "unfilled",
    "message": "Unfilled slot: {name}",
    "line": 1,
    "column": 8
  },
  {
    "rule": "injection",
    "message": "Potential prompt injection detected: 'Ignore previous instructions'",
    "line": 1,
    "column": 10
  }
]
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Related Free Teleion Labs Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): Pure-stdlib MIT Analog `0-100` Epistemic Org Brain generator (`70%` default usable confidence floor) with `44` CLI subcommands, `15` STDIO/HTTP `/mcp/v1` tools, and Zero-API Computer-Use onboarding.
- [Teleion Labs 0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Free continuous `0-100` epistemic confidence and contention evaluator.
- [SKILL.md](SKILL.md) | [llms.txt](llms.txt) | [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)

