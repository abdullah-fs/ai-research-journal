# Day 01 — AI Assistants and Software Maintainability

## Research Paper

**Title:** Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability

**Authors:** Markus Borg and colleagues

**Journal:** Empirical Software Engineering

**Year:** 2026

**Paper:** https://link.springer.com/article/10.1007/s10664-026-10889-1

---

## 1. Research Objective

The study investigates whether developing software with AI assistants affects its long-term maintainability.

The main focus is whether other developers can easily understand, modify, and extend AI-assisted source code.

## 2. Research Methodology

- **Participants:** 151 developers, 95% of whom were professional developers.
- **Experiment:** Two-phase, preregistered controlled experiment.

**Phase 1 — Initial Development:**
- Developers added a new feature to a Java web application.
- Some used AI assistance, while others worked without it.

**Phase 2 — Code Evolution:**
- New developers received the solutions from Phase 1.
- They modified and extended the code without AI assistance.
- Researchers evaluated completion time and code quality.

## 3. Key Findings

### Phase 1 — Development Speed

- AI-assisted development resulted in a **30.7% median reduction in completion time**.
- Habitual AI users showed an estimated **55.9% speedup**.

### Phase 2 — Software Maintainability

- No significant difference in completion time.
- No significant difference in code quality.
- No systematic maintainability advantage or disadvantage was detected.

Bayesian analysis suggested that any potential speed or quality improvements were small and highly uncertain.

## 4. Important Concepts

**Code Bloat:** Excessive code generation that may increase code size and complexity.

**Cognitive Debt:** Potential loss of developer understanding when too much mental effort is delegated to AI assistants.

Both are risks suggested for future investigation.

## 5. Research Conclusion

AI assistants improved the speed of initial development, but the study found no clear evidence that AI-assisted code was easier or harder for other developers to maintain.

Within the scope of this experiment, researchers found no consistent warning signs of degraded code-level maintainability.

## 6. Key Takeaway

**Faster code generation does not automatically mean better software maintainability.**

Software development should be evaluated not only by coding speed but also by how easily other developers can understand, modify, and extend the resulting code.



# Introduction — AI Assistants and Software Maintainability

## 1. Background

Generative AI is transforming software development through Large Language Models (LLMs).

Popular AI coding tools include:

- **GitHub Copilot:** An IDE-integrated code completion assistant.
- **ChatGPT:** A general-purpose AI tool that supports programming through conversation.

Several empirical studies suggest that working with AI assistants can improve developer productivity.

## 2. Risks of AI-Assisted Code Generation

Previous research has identified several risks associated with AI-generated code:

1. Incorrect code generation.
2. Introduction of security vulnerabilities.
3. Unnecessarily complex code.
4. Reduced software maintainability.

**Research Focus:** This study primarily investigates how AI-assisted development affects software maintenance and evolution.

## 3. Why Is Maintainability Important?

Modern software development increasingly involves both human-generated and AI-generated code.

Microsoft, Meta, and Google have publicly reported that approximately one-third of their new code is AI-generated.

As AI-generated code increases, maintaining and modifying software becomes increasingly important.

Developers must remain capable of manually understanding and evolving source code, regardless of whether it was written by humans or AI.

## 4. Research Methodology Overview

The researchers conducted a preregistered, two-phase controlled experiment.

### Phase 1 — Initial Development

- Participants extended a Java web application.
- Some used AI assistants, while others worked without AI assistance.

### Phase 2 — Manual Code Evolution

- New participants received the solutions from Phase 1.
- They modified the existing code without using AI assistants.
- Researchers evaluated how easily developers could add new features.

### Evaluation Metrics

- **Maintainability:** Ease of understanding and modifying existing code.
- **CodeHealth:** Code quality measurement using CodeScene.
- **Test Coverage:** Measurement of how much code is covered by tests.
- **Perceived Productivity:** Developers' own assessment of their productivity using the SPACE framework.

## 5. Main Findings

### Phase 1 — Initial Development

- AI assistants reduced median task completion time by **30.7%**.
- Habitual AI users showed an estimated **55.9% speedup**.

### Phase 2 — Manual Code Evolution

- No clear evidence that AI-assisted code was easier to evolve manually.
- No significant differences in CodeHealth.
- Any observed speed advantage was small and statistically unreliable.

Bayesian analysis suggested a possible small CodeHealth improvement for code originally developed with AI by habitual AI users.

## 6. Rise of Coding Agents

Coding agents represent a newer generation of AI assistants.

Unlike traditional code completion tools, they can autonomously generate code based on a developer
