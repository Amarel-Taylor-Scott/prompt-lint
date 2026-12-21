---
name: prompt-lint
description: Pure-stdlib Python linter for prompt templates detecting unfilled {slots}, unbalanced braces, injection-risky phrases, and excessive length, calibrated on 0-100 analog confidence levels (70% default usable floor).
---

# prompt-lint

Use this skill to statically lint prompt templates before runtime dispatch so unfilled placeholders, broken braces, prompt-injection patterns, and oversized prompts are caught deterministically with zero third-party dependencies.

## Core Symbols & CLI

- `LintRule` (`UNFILLED`, `UNBALANCED`, `INJECTION`, `LENGTH`) and `Issue(rule, message, line, column, raw)` in `prompt_lint.py`.
- `lint_prompt(prompt, rules=None, max_length=...)`: Returns structured `list[Issue]` findings with line and column offsets.
- Helpers: `find_unfilled_slots`, `find_unbalanced_braces`, `find_injection_risks`, `check_length`.
- CLI usage:
  - `python3 prompt_lint.py prompt.txt`
  - `python3 prompt_lint.py prompt.txt --max-length 500`

## 0-100 Analog Confidence Calibration

Map structured lint findings into continuous `0-100` analog readiness signals (`confidence_0_100`, `signal_strength_0_100`, `contention_0_100`) evaluated against the **`70%` (`70/100`) Default Usable Confidence** floor:

- Clean prompt templates (`0` issues) carry high execution readiness (`>= 70/100`).
- Unfilled slots, unbalanced braces, or injection-risky phrases elevate `contention_0_100` and pull readiness continuously below `70/100`, halting unreviewed dispatch until repaired.

## Verification Workflow

```bash
python3 -m py_compile prompt_lint.py test_prompt_lint.py
python3 -m pytest -q test_prompt_lint.py
```

## Related Ecosystem

- Free Zero-API Computer-Use Onboarding & Pre-Click 70% Confidence Co-Pilot: https://teleionlabs.com/computer-use
- Local documentation index: [README.md](README.md), [llms.txt](llms.txt), [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md)
