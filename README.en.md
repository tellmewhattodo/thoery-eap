# Explicit Abstraction Principle (EAP)
## On the Value of Thought in the Age of LLMs

> Author: [tellmewhattodo](https://github.com/tellmewhattodo)
>
> **EAP** is a theoretical framework about how thought gains functional value in LLM-dominated cognitive environments.
>
> **Core proposition**: The functional value of thought is proportional to its external reconstructability.

This repository contains the complete EAP theory, practical implementations, case references, and publication materials.

```mermaid
flowchart TB
    P[Core Proposition] --> S[Thought Value<br/>∝ External Reconstructability]
    S --> V1[E ↑ Explicitness]
    S --> V2[R ↓ Reconstruction Cost]
    S --> V3[S ↑ Stability]
    V1 & V2 & V3 --> M[Maximized Functional Value]
    style P fill:#1A237E,color:#fff
    style S fill:#7C4DFF,color:#fff
    style M fill:#43A047,color:#fff
```

---

## Repository Structure

```
theory-eap/
├── paper/
│   ├── eap-explicit-abstraction-principle.md    # Full paper (Chinese, 6 chapters)
│   └── eap-explicit-abstraction-principle.en.md # Full paper (English, same chapter order)
├── references/
│   ├── eap-theory-framework.md                  # Formal theory framework
│   └── eap-abstract.md                          # English abstract
├── practice/
│   ├── opencode-skill/                          # Runnable EAP skill
│   │   ├── SKILL.md                             # Skill definition (12.2K)
│   │   └── references/
│   └── case-studies/
│       └── neat-skill.md                        # Neat methodology reference
├── README.md                                    # Chinese version
└── README.en.md                                 # English version (this file)
```

---

## The Paper

`paper/eap-explicit-abstraction-principle.md` covers six chapters:

| Ch | Title | Key Content |
|----|-------|-------------|
| 1 | Introduction | Infinite layers of pre-abstraction; definition of abstraction |
| 2 | EAP Framework | Core proposition, E/R/S variables, EAP principle, linguistic corollary |
| 3 | Language as Interface | Grammar constraints, vocabulary correspondence, English-Chinese hybrid |
| 4 | Case Study | Neat methodology |
| 5 | Implications | Paradigm shift, cost depreciation, new capability definition |
| 6 | Logical Proof | Information-theoretic formalization |

All key concepts carry parallel English definitions alongside the Chinese text.

---

## Three Core Variables

| Variable | Meaning | Low | High |
|----------|---------|-----|------|
| **E** (Explicitness) | How much structure is externally encoded | Relies on implicit context | Variables explicit, relations encoded |
| **R** (Reconstruction Cost) | Cost to recover full meaning externally | Requires extensive guessing | Directly parseable |
| **S** (Stability) | Consistency across reconstructors | Ten people, ten interpretations | All reconstruct the same structure |

**EAP Principle**: Functional value is maximized as E↑, R↓, S↑.

---

## Practice

### Neat Methodology

A reverse-constraint mechanism: when Neat is loaded into an LLM, it actively questions the user's input, forcing implicit abstractions to become explicit. The user's E-value rises not through their own effort but through the LLM's structured interrogation.

### OpenCode Skill

The `practice/opencode-skill/` directory contains a runnable skill that injects EAP theory into AI agent behavior:

| Feature | Description |
|---------|-------------|
| **Trigger signals** | 10 patterns of low-explicitness input |
| **5-step guide** | Diagnose → Identify → Question → Rewrite → Verify |
| **Abstraction chain** | 5 levels from requirement to implementation |
| **Examples** | 3 full dialog examples |

---

## License

Author: [tellmewhattodo](https://github.com/tellmewhattodo)

License TBD. Contact the author for collaboration inquiries.

---

[中文版 →](README.md)
