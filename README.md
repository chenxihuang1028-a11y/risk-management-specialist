# Risk Management Specialist Skill

A standalone Claude Skill for **ISO 14971:2019** medical-device risk management
across the product lifecycle: risk management planning, risk analysis, risk
evaluation, risk control, and post-production information analysis.

This repository is a redistribution of an upstream skill — see
[`ATTRIBUTION.md`](ATTRIBUTION.md) for provenance and the list of packaging
changes.

> **Use boundary:** The bundled risk matrix and RPN thresholds are *illustrative
> defaults*, not values mandated by ISO 14971. A qualified risk owner must
> define and approve device-specific acceptability criteria, verify control
> effectiveness, and approve regulated records. This skill supports analysis and
> drafting; it does not certify compliance or replace clinical, engineering, or
> regulatory judgment.

## Contents

| Path | What it is |
|---|---|
| `SKILL.md` | The skill itself — workflows, templates, and decision frameworks |
| `scripts/risk_matrix_calculator.py` | Risk matrix / FMEA RPN calculator |
| `scripts/fmea_analyzer.py` | Design & process FMEA analyzer and summarizer |
| `references/iso14971-implementation-guide.md` | ISO 14971 clause-by-clause implementation guide |
| `references/risk-analysis-methods.md` | FMEA, FTA, HAZOP, PHA and related methods |
| `references/risk-assessment-templates.md` | Ready-to-fill risk assessment templates |

## Install

Drop the repository into your Claude Skills directory:

```bash
git clone https://github.com/chenxihuang1028-a11y/risk-management-specialist.git \
  ~/.claude/skills/risk-management-specialist
```

The scripts use only the Python standard library — no `pip install` needed.

```bash
python3 --version   # expect Python 3.9+
```

## Usage

The skill activates when a request mentions risk management, ISO 14971, risk
analysis, FMEA, fault tree analysis, hazard identification, risk control, risk
matrix, benefit-risk analysis, residual risk, risk acceptability, or post-market
risk.

The bundled scripts also run standalone:

```bash
# Risk matrix: probability x severity
python3 scripts/risk_matrix_calculator.py -p 3 -s 4

# FMEA RPN: severity x occurrence x detection
python3 scripts/risk_matrix_calculator.py --fmea -s 8 -o 4 -d 6

# Show the matrix and the rating criteria
python3 scripts/risk_matrix_calculator.py --show-matrix
python3 scripts/risk_matrix_calculator.py --list-criteria

# Interactive walkthrough
python3 scripts/risk_matrix_calculator.py --interactive

# Analyze an FMEA worksheet
python3 scripts/fmea_analyzer.py --type design --data fmea.json --output json
python3 scripts/fmea_analyzer.py --interactive
```

Both scripts accept `--output text|json`; `--help` lists every flag.

## Workflows covered

- Risk Management Planning
- Risk Analysis (hazard identification, hazardous situations, harm sequences)
- Risk Evaluation (against defined acceptability criteria)
- Risk Control (option analysis, implementation, residual risk, benefit-risk)
- Post-Production Risk Management (post-market surveillance feedback loop)

See [`SKILL.md`](SKILL.md) for the full workflows, templates, and decision
frameworks.

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2025 Alireza Rezvani.
