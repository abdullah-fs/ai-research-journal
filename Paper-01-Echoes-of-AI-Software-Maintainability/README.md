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
