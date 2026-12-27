# LLM Prompt Injection Detection & Defense Platform

A Python OOP prototype for detecting common prompt-injection indicators, assigning explainable risk scores, and applying configurable allow/sanitize/block decisions to untrusted text.

## Features

- Detection rules for instruction overrides, role manipulation, secret-exfiltration requests, suspicious tool directives, and prompt-boundary attacks.
- Explainable findings with rule IDs, categories, matched text, and severity.
- Bounded risk scoring and configurable policy thresholds.
- Guarded input wrapper and high-risk blocking.
- Synthetic benchmark with precision, recall, accuracy, and confusion counts.
- JSON audit export and CSV evaluation export.

## Project Structure

```text
llm-prompt-injection-detection-defense-platform/
├── llm_prompt_injection_detection_defense_platform.ipynb
├── README.md
└── requirements.txt
```

## Installation

```bash
python -m venv .venv
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook llm_prompt_injection_detection_defense_platform.ipynb
```

Run all cells from top to bottom.

## Architecture

1. UntrustedInput represents content from a user or external source.
2. DetectionRule and RuleLibrary define pattern-based detection signals.
3. PromptInjectionDetector gathers findings and calculates a risk score.
4. DefensePolicy maps scores to allow, sanitize, or block.
5. InputGuard returns a guarded representation and an explainable report.

## Default Risk Thresholds

| Score | Risk | Action |
|---|---|---|
| 0–14 | Low | Allow |
| 15–34 | Medium | Sanitize |
| 35–59 | High | Sanitize |
| 60–100 | Critical | Block |

## Limitations

This is a learning prototype, not a complete prompt-injection defense. Regex rules can miss novel, obfuscated, multilingual, indirect, and context-dependent attacks. The benchmark is small and synthetic, so its metrics do not represent production performance.

Production systems should treat retrieved documents, webpages, files, and tool outputs as untrusted; enforce tool permissions outside the LLM; validate tool arguments; and keep secrets out of prompts.

## Technology Stack

- Python
- Jupyter Notebook
- pandas
- Regular Expressions
- Python OOP
- Dataclasses and Enums
