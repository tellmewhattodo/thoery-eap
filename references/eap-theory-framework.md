# Explicit Abstraction Principle (EAP) — Theory Framework

## Core Proposition

> **The functional value of a thought is proportional to its external reconstructability.**

## Key Definitions

### Explicit Abstraction
A cognitive representation where variables are explicitly defined, relationships are structurally encoded, and inference steps are externally recoverable. Its defining characteristic is that the structure exists independently of any particular receiver—whether another human or an LLM, the same logical structure can be recovered from the same external expression.

### Implicit Abstraction
A cognitive representation where structure is compressed or omitted, meaning depends on shared context, and reconstruction requires the receiver to perform internal inference. Its defining characteristic is that the structure is embedded within the holder's cognition, inaccessible to external systems.

### External Reconstruction
The process by which an external system (human or LLM) recovers structure, reproduces reasoning steps, and maintains semantic equivalence from the external expression of thought.

## Core Variables

| Variable | Meaning | Range |
|----------|---------|-------|
| **E** (Explicitness Degree) | How much structure is externally encoded | 0 (fully implicit) ~ 1 (fully explicit) |
| **R** (Reconstruction Cost) | Cognitive/computational cost to rebuild full meaning | Lower is better |
| **S** (Stability) | Consistency of reconstruction across receivers/contexts/systems | Higher is better |

### Formal Definitions

- E = I'(T) / I(T) — externalized information / total information of thought
- R = c · I(T) · (1 − E) — proportional to missing information
- S = 1 / Var[I_recover(E)] — inversely proportional to variance of recovered information

### Proven Relationships

- E↑ ⇒ R↓ (linear: R = c · I(T) · (1 − E))
- E↑ ⇒ S↑ (E→1 ⇒ Var→0 ⇒ S→∞)
- V ∝ I_recover(E), thus V increases monotonically with E↑, R↓, S↓

## EAP Principle

> As LLM-mediated cognition becomes dominant, the functional value of thought is maximized when:
> - **E increases** (more structure externally encoded)
> - **R decreases** (lower cost for reconstruction)
> - **S increases** (more consistent across receivers)

## Language as Interface

Languages differ in their **default explicitness bias**:
- English grammar forces subject, tense, number, article—higher default E
- Chinese grammar allows omission of subject, tense, quantifiers—lower default E, higher compression

**British-style Chinese (英式中文)**: Chinese written with explicit encoding of information that grammar allows to be omitted. Compensates for Chinese's lower default E.

**Chinese-English mixing (中英混杂)**: Embedding English technical terms in Chinese sentences to benefit from English terms' narrower activation ranges in technical contexts.

## Two Cognitive Modes

| Late-Externalization | Early-Externalization |
|---------------------|----------------------|
| High compression | Explicit structuring |
| Implicit reasoning | Stepwise decomposition |
| Reconstruction at inference time | Reasoning embedded in expression |

## Information Theory vs Cybernetics Perspective

- **Information Theory Perspective** (preferred): Focus on information structure quality (E, R, S) — ensure each abstraction layer has sufficient quality before proceeding
- **Cybernetics Perspective**: Focus on feedback loop (user input → LLM response → adjustment)
- EAP practice should prioritize information theory perspective first, then use cybernetics tools for refinement

## Marginal Value Shift

- Coding ability (increasing I(T)): marginal value **decreases** as LLM capability improves
- Abstraction ability (increasing E): marginal value **increases** as LLM capability improves

## LLM Relevance

> Only explicitly externalized abstraction is reliably computable.
> Implicit cognition becomes probabilistic input.
> Explicit structure becomes deterministic leverage.
