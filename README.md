# Explicit Abstraction Principle (EAP)
## Theory and Practice in the Age of LLMs

> **EAP** is a theoretical framework about how thought gains functional value in LLM-dominated cognitive environments.
>
> **Core proposition**: The functional value of thought is proportional to its external reconstructability.
>
> **In practice**: EAP provides a systematic methodology for designing work systems — from pipeline architecture, to confidence quantification, to meta-analysis, to knowledge accumulation.

This repository contains the complete EAP theory, its practical implementations, real-world case studies, and supporting materials for publication and collaboration.

---

## Repository Structure

```
theory-eap/
├── paper/
│   └── eap-explicit-abstraction-principle.md   # Complete paper (898 lines, ~100K chars)
├── references/
│   ├── eap-theory-framework.md                  # Formal theory framework (4K)
│   └── eap-abstract.md                          # English abstract (1.8K)
├── practice/
│   ├── opencode-skill/                          # Runnable EAP skill (OpenCode format)
│   │   ├── SKILL.md                             # Skill definition with behavior injection
│   │   └── references/
│   └── case-studies/
│       └── case-neat.md                         # Neat methodology
├── README.md                                    # This file
```

---

## The Paper

The main paper `paper/eap-explicit-abstraction-principle.md` covers:

| Chapter | Title | Key Content |
|---------|-------|-------------|
| 1 | Introduction | Infinite layers of pre-abstraction; definition of abstraction |
| 2 | EAP Framework | Core proposition, 3 definitions (E/R/S), EAP principle, linguistic corollary |
| 3 | Language as Interface | English grammar constraints, vocabulary correspondence, English-Chinese hybrid |
| 4 | Case Studies | Neat methodology |
| 5 | Theoretical Implications | Paradigm shift, cost depreciation, new capability definition |
| 6 | Logical Proof | Information-theoretic formalization of EAP |

> Written in "English-Chinese" (英式中文) style — Chinese syntax with English explicitness preferences. All key concepts carry parallel English definitions for precision.

---

## Key Concepts

### Core Proposition

> **The functional value of thought is proportional to its external reconstructability.**
>
> *思维的功能价值，与其外部可重建性成正比。*

In an LLM-dominated cognitive environment, thought that cannot be externalized — cannot be received, processed, and executed by an external system — has zero functional value. This shift redefines cognition from "internal process" to "external structure generation."

### Three Core Variables

| Variable | Meaning | Low | High |
|----------|---------|-----|------|
| **E** (Explicitness Degree, 显式度) | How much structure is externally encoded | Relies on implicit context | Variables explicit, relations encoded |
| **R** (Reconstruction Cost, 重建成本) | Cost to recover full meaning externally | Requires extensive guessing | Directly parseable and executable |
| **S** (Stability, 稳定性) | Consistency across different reconstructors | Ten people, ten interpretations | All receivers reconstruct the same structure |

**EAP Principle**: V ∝ I_recover(E) — functional value is maximized as E↑, R↓, and S↑.

### Definition of Abstraction

> "Abstraction" is not vagueness or philosophical contemplation. It is **the link in an information-processing chain where a small set of constraints drives a large amount of LLM work** — as a verb, the act of constructing those few constraints; as a noun, the result of that construction.

This definition follows Hayek's approach in *The Constitution of Liberty*: reclaiming a word overloaded by daily usage and grounding it for theoretical discussion.

---

## Case Studies

### 1. Neat Methodology (Section 4.1)

A reverse-constraint mechanism: when Neat is loaded into an LLM, it actively questions the user's input, forcing implicit abstractions to become explicit. The user's E-value rises not through their own effort but through the LLM's structured interrogation.

---

## OpenCode Skill

The `practice/opencode-skill/` directory contains a runnable skill that injects EAP theory into AI agent behavior:

| Feature | Description |
|---------|-------------|
| **Trigger signals** | 10 patterns of low-explicitness input (missing variables, implicit assumptions, ambiguous vocabulary, etc.) |
| **5-step guide** | Diagnose E/R/S → Identify missing elements → Structured questioning → English-Chinese rewriting → Level completeness check |
| **Abstraction chain** | 5 levels from requirement (why) to implementation (how) |
| **Dialog examples** | 3 full examples: fuzzy requirement, ambiguous vocabulary, level jumping |

The skill is in OpenCode format and can be loaded into any OpenCode-compatible agent (OpenCode, Codex, Claude Code, etc.).

---

## License

TBD — Contact the author for collaboration inquiries.

---

## Author

Part of the AI Impact Analysis project series. For questions or collaboration, open an issue or contact via GitHub.

### Repository

`git@github.com:tellmewhattodo/thoery-eap.git`

---

## Related

- [中文版 README](README.zh.md)
