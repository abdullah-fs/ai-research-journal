# Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability

## 1. Research Overview

**Paper Title:** Echoes of AI: Investigating the downstream effects of AI assistants on software maintainability

**Authors:** Markus Borg, Dave Hewett, Nadim Hagatulah, Noric Couderc, Emma Söderberg, Donald Graham, Uttam Kini, and Dave Farley

**Journal:** Empirical Software Engineering  
**Publication Date:** June 9, 2026  
**Year:** 2026

**Research Paper:** https://link.springer.com/article/10.1007/s10664-026-10889-1

### Main Research Question

Does using AI assistants during software development affect the maintainability of the code that other developers will work on later?

The paper investigates whether AI-assisted code is easier, harder, or equally easy for another developer to understand, modify, and extend.

---

## 2. The Problem: Productivity vs. Maintainability

AI assistants such as GitHub Copilot, ChatGPT, and Cursor can help developers write code faster.

However, software development is not only about writing code. Software also needs to be:

- Easy to understand.
- Easy to modify.
- Easy to test.
- Easy to extend.
- Easy to maintain over time.

This creates an important question:

**Does writing code faster with AI also produce code that is easier to maintain in the future?**

For example:

Imagine a developer uses AI to build a complete authentication system in a short time.

The system works correctly, but another developer later needs to add password recovery, update authentication logic, or fix a security issue.

If the generated code is difficult to understand or modify, the initial speed advantage may create additional maintenance work.

Therefore, faster development does not automatically mean better software engineering.

---

## 3. Understanding Software Maintainability

According to the ISO 25010 quality model, maintainability is the degree of effectiveness and efficiency with which a software product or system can be modified to improve it, correct it, or adapt it to changes in the environment and requirements.

ISO 25010 identifies five maintainability sub-characteristics:

1. **Modularity:** Software is divided into independent components that can be changed separately.
2. **Reusability:** Components can be reused in other systems or situations.
3. **Analyzability:** Developers can understand the code and identify problems.
4. **Modifiability:** Developers can modify the software without introducing unnecessary problems.
5. **Testability:** Software can be tested effectively to verify its behavior.

### Example

Suppose an application has a poorly organized backend.

A developer wants to add a new feature but first needs to understand several unrelated files and functions.

This increases the time and effort required for maintenance.

In contrast, a well-organized application with clear modules and responsibilities makes future changes easier.

**Key Idea:** Maintainability is not simply about whether code works today. It is also about how easily developers can change it tomorrow.

---

## 4. Technical Debt and Code Smells

### Technical Debt

Technical Debt refers to design or implementation decisions that provide short-term benefits but make future software changes more expensive or difficult.

Example:

A developer writes duplicate code instead of creating a reusable function.

This may save time initially, but when the same logic needs to change in several places, maintenance becomes more difficult.

### Code Smells

Code smells are patterns in source code that indicate potential design or implementation problems.

Examples include:

- Duplicate code.
- Long methods.
- Complex conditional logic.
- Poor naming.
- Unnecessary complexity.

Code smells do not necessarily mean that the program is broken. However, they can make the code harder to understand, modify, and maintain.

### CodeHealth

The researchers used CodeScene's CodeHealth metric to assess code maintainability.

- It ranges from 1 to 10.
- A score of 10 represents a file with no detected code smells.
- Detected code smells reduce the score.
- The overall score across files uses a file-size-weighted average.

The researchers also used task completion time and test coverage to evaluate different aspects of maintainability.

---

## 5. Three Generations of AI Coding Assistants

The paper organizes AI coding assistants into three generations.

### Generation 1: Code Completion Tools

Examples:
- GitHub Copilot
- Tabnine
- Gemini Code Assist
- IBM watsonx Code Assistant

These tools suggest code while developers are writing it.

They generally work with nearby code and provide suggestions such as completing a line, method, or function.

Two common interaction patterns are:

- **Acceleration Mode:** The developer already knows what to write and uses AI to write it faster.
- **Exploration Mode:** The developer is unsure how to solve something and uses AI to explore possible solutions.

### Generation 2: Chat-Based Programming Tools

Examples:
- ChatGPT
- Cursor
- Windsurf

These tools allow developers to describe tasks using natural language.

They can generate larger pieces of code, explain existing code, suggest solutions, and help implement complete functions.

Compared with code completion tools, they can work with larger amounts of context.

### Generation 3: Autonomous Coding Agents

Examples discussed in the paper:
- Claude Code
- Sonargraph's Amp
- OpenAI Codex

These tools accept high-level tasks and can perform multiple development activities autonomously.

Their workflow can include:

1. Plan the task.
2. Execute the plan.
3. Validate the result.
4. Revise the implementation.

They may also use project-level context, persistent memory, test runners, linters, and other development tools.

**Important Limitation:** The experiment was conducted in late 2024. Therefore, its empirical findings largely predate the rise of third-generation autonomous coding agents.

---

## 6. Research Gap

Previous studies had already investigated whether AI assistants improve developer productivity.

However, the researchers identified a lack of empirical research specifically examining the downstream maintainability of AI-assisted code.

In other words, earlier research often asked:

**Can AI help developers write code faster?**

This paper asks a different question:

**What happens when another developer has to maintain and extend that AI-assisted code later?**

The researchers designed their experiment to investigate this gap.

---

## 7. Research Methodology

The researchers conducted a two-phase, preregistered controlled experiment.

### Participants

- Total participants: 151.
- Approximately 95.4% were professional software developers.
- The study collected solutions from both AI-assisted and non-AI-assisted development.

### Development Environment

Participants worked on a Java web application called RecipeFinder, built using Spring Boot.

The experiment involved two development tasks.

### Phase 1: Initial Feature Development

Participants were asked to add a new feature to the RecipeFinder application.

There were two groups:

- **AI-dev group:** Developers could use AI assistants.
- **Non-AI-dev group:** Developers worked without AI assistants.

The purpose was to observe how AI assistance affected initial development.

### Phase 2: Manual Code Evolution

New developers were given solutions created during Phase 1.

They were randomly assigned to work on either:

- Code originally developed with AI assistance.
- Code originally developed without AI assistance.

They were not allowed to use AI assistants during this phase.

Their task was to modify the existing application by adding another feature.

This phase was particularly important because it measured how easily a different developer could understand and extend the existing code.

### Why Was Phase 2 Important?

Imagine two developers:

- Developer A creates a feature using AI.
- Developer B creates the same feature without AI.

Later, a third developer receives both solutions and must add another feature without AI.

If one solution is easier to understand and modify, it may have better downstream maintainability.

This is the central idea behind the experiment.

---

## 8. What Did the Researchers Measure?

The researchers used multiple measurements rather than relying on a single metric.

### 1. Task Completion Time

How much time did developers need to complete their assigned tasks?

This helped estimate the effort required to develop or evolve the software.

### 2. CodeHealth

How maintainable was the submitted source code according to CodeScene's CodeHealth metric?

### 3. Test Coverage

How much of the code was covered by automated tests?

Test coverage helps assess how much code is exercised by tests, although high coverage alone does not guarantee correct or high-quality tests.

### 4. Perceived Productivity

The researchers used the SPACE framework to discuss developer productivity.

SPACE includes five dimensions:

- **S — Satisfaction and Wellbeing:** How developers feel about their work.
- **P — Performance:** Whether the work produces reliable and useful outcomes.
- **A — Activity:** The amount of work or output completed.
- **C — Communication and Collaboration:** How developers exchange information and coordinate.
- **E — Efficiency and Flow:** How smoothly developers make progress.

The study also collected written feedback from participants.

---

## 9. Main Research Findings

### Finding 1: AI Assistants Improved Initial Development Speed

During Phase 1, AI assistance reduced the median task completion time by **30.7%** across the sample.

For habitual AI users, the estimated speedup was **55.9%**.

This supports earlier research suggesting that AI assistants can accelerate software development.

However, the researchers also found that individual proficiency in Java was even more important in their study.

### Finding 2: No Clear Maintainability Advantage or Disadvantage

During Phase 2, the researchers did not find a statistically significant difference in how easily developers could evolve AI-assisted and non-AI-assisted code.

The median completion times were:

| Original Code Type | Median Completion Time |
|---|---:|
| AI-assisted code | 136 minutes |
| Non-AI-assisted code | 173 minutes |

Although the AI-assisted group had a lower median completion time, the difference was not statistically significant.

The reported p-value was 0.56.

Therefore, the results do not establish that AI-assisted code is easier to maintain.

They also do not establish that it is harder to maintain.

### Finding 3: No Significant Overall CodeHealth Difference

The reported CodeHealth scores were:

| Original Code Type | CodeHealth |
|---|---:|
| AI-assisted code | 8.49 |
| Non-AI-assisted code | 8.44 |

The difference was not statistically significant (p = 0.24).

Bayesian analysis suggested a small positive CodeHealth signal when the original solution had been developed with AI by a habitual AI user.

However, this signal was small and uncertain.

### Finding 4: No Significant Difference in Test Coverage

Both groups had a median test coverage of 70%.

The difference was not statistically significant (p = 0.49).

Therefore, the study did not find clear evidence that prior AI assistance improved or reduced test coverage in Phase 2.

### Finding 5: Developer Skills Still Matter

The researchers found that the original developer's Java proficiency had a stronger influence than AI use in their study.

This is important because AI assistance does not remove the need for programming knowledge.

A developer still needs to understand the code, evaluate suggestions, identify problems, and make appropriate technical decisions.

---

## 10. Code Quality: Positive and Negative Observations

The researchers also examined the source code and participant feedback.

### Positive Observations

Some AI-assisted solutions showed:

- Fewer violations related to algorithmic complexity.
- Fewer documentation-related violations in some cases.
- Potential benefits for understanding and onboarding into unfamiliar code.
- Some useful refactoring and implementation choices.

These observations suggest that AI-generated code is not automatically poor quality.

### Negative Observations

Some AI-assisted solutions also showed surface-level issues, such as:

- Unnecessary formatting.
- Poor or inconsistent naming.
- Verbose code.
- Boilerplate code.
- Unnecessary code structures.

The important point is that AI assistance can produce both useful and unnecessary code.

The quality of the result depends on the task, tool, developer, and how the generated code is reviewed.

---

## 11. Future Risks Discussed by the Researchers

The paper discusses important concerns that need further investigation.

These concerns should not be confused with proven negative results from the experiment.

### 1. Code Bloat

Code bloat means that a codebase grows unnecessarily because developers generate more code than the actual problem requires.

For example:

A developer asks AI to implement a simple feature. Instead of adding only the necessary functionality, AI generates:

- Unnecessary helper functions.
- Duplicate logic.
- Extra files.
- Unused dependencies.
- Overly complicated implementations.

When this happens repeatedly, the codebase can become larger and more difficult to understand.

The researchers warn that even code of reasonable quality can become difficult to maintain when the volume of code grows excessively.

### 2. Cognitive Debt

Cognitive debt refers to the possible long-term cost of repeatedly delegating mental effort to AI tools.

Consider this example:

A beginner asks AI to generate a complete backend using Node.js and Express.

The code works, but the developer does not understand:

- How authentication works.
- Why middleware is required.
- How JWT verification happens.
- How database queries are handled.
- How errors are managed.

Later, when something breaks, the developer struggles to identify the root cause.

The developer has working code but lacks a deep understanding of the system.

The researchers warn that excessive reliance on AI could gradually weaken developers' understanding of software systems and core programming skills.

**Important Evidence Distinction:** The paper discusses an EEG experiment involving AI-assisted essay writing as related evidence about cognitive effort and learning. That experiment was not a software development experiment. Therefore, it does not directly prove that AI coding tools cause cognitive debt in software engineers.

### 3. Keepskilling

The researchers introduce the idea of "keepskilling" as a complement to upskilling and reskilling.

The idea is that developers should continuously maintain their existing core skills, even when AI can perform some tasks for them.

For example:

- Continue practicing manual debugging.
- Understand the code generated by AI.
- Write and review tests.
- Learn system architecture.
- Practice solving problems independently.

The goal is not to reject AI. It is to prevent developers from losing the skills needed to understand and maintain software.

---

## 12. Limitations of the Research

The findings should be interpreted within the boundaries of the experiment.

### 1. Short-Term Study

The experiment measured short-term maintenance effects.

It cannot establish what happens to a codebase after several years of AI-assisted development.

### 2. Individual Developers

The experiment focused on individual developers.

Real software engineering involves teams, communication, code reviews, shared ownership, and organizational processes.

### 3. Small Application

The experiment used a relatively small Java/Spring Boot application.

The results may differ in large, complex, industrial-scale systems.

### 4. One Technology Stack

The study focused on Java and Spring Boot.

Its results cannot automatically be generalized to every programming language or development environment.

### 5. Security Was Not Investigated

The study focused on maintainability and did not directly investigate software security.

Therefore, its findings should not be used to conclude that AI-assisted code is secure.

### 6. Limited Statistical Power

Phase 2 had 75 participants.

The researchers explain that this sample size could detect relatively large effects but was less capable of identifying small or moderate effects.

Consequently, a statistically non-significant result does not prove that there is absolutely no effect.

### 7. Participant Representation

The sample was heavily male (95%) and geographically uneven.

This limits how confidently the results can be generalized to the entire developer population.

### 8. AI Tools Have Changed

The experiment was conducted in late 2024.

Modern autonomous coding agents and newer development workflows were not adequately represented.

Their effects require separate investigation.

---

## 13. Conclusion of the Research

The study provides two important observations.

First, AI assistants can significantly reduce the time required to complete initial development tasks.

Second, the researchers found no clear evidence that code developed with AI assistance was systematically easier or harder for another developer to maintain in their experiment.

The study did not identify consistent warning signs of degraded code-level maintainability within its tasks and measurements.

However, the researchers highlight future concerns about excessive code generation, cognitive debt, and the possible loss of core developer skills.

**Central Conclusion:**

AI can help developers write code faster, but faster code generation does not automatically produce better maintainability.

Software engineers must continue to understand, review, test, and maintain the software they build with AI.

---

## 14. Practical Lessons for Software Engineers

Based on the findings and concerns discussed in the paper:

1. **Do not measure productivity only by coding speed.** Software quality and future maintenance also matter.
2. **Understand AI-generated code.** Do not accept code simply because it works.
3. **Review generated implementations.** Look for unnecessary complexity, duplicate logic, and unused code.
4. **Keep practicing problem-solving.** AI should support your thinking rather than replace it.
5. **Maintain core programming skills.** Debugging, testing, architecture, and code analysis remain important.
6. **Think about future developers.** Code should be understandable and modifiable by someone other than its original author.
7. **Use AI as an assistant.** The developer remains responsible for evaluating the final implementation.

---

## 15. Important Research Questions for Future Investigation

This paper opens several questions for further research:

1. Does AI-assisted development affect maintainability over several years?
2. Do autonomous coding agents create different maintenance challenges from code completion tools?
3. What happens when both the original developer and the future maintainer use AI assistants?
4. Can excessive AI use lead to a measurable loss of programming and debugging skills?
5. Does code bloat increase as developers generate larger amounts of code?
6. How does AI-assisted development affect security and architectural decisions?
7. What practices can help developers maintain their technical skills while using AI?

---

## 16. Key Terms to Remember

| Term | Meaning |
|---|---|
| Maintainability | How easily software can be understood and modified |
| Technical Debt | Short-term implementation decisions that increase future costs |
| Code Smell | A code pattern that may indicate a maintainability problem |
| CodeHealth | CodeScene's metric for assessing code-level maintainability |
| Test Coverage | The proportion of code exercised by tests |
| RCT | Randomized Controlled Trial |
| Bayesian Analysis | A statistical approach that estimates uncertainty using probability distributions |
| Code Bloat | Unnecessary growth in the size and complexity of a codebase |
| Cognitive Debt | Possible long-term costs of delegating too much mental effort to AI |
| Keepskilling | Continuously maintaining existing technical skills |
| Coding Agent | An AI tool that can plan and execute multi-step development tasks |

---

## 17. Final Takeaway

The most important lesson from this paper is that software engineering is not just about producing code quickly.

A successful software engineer must understand the problem, design an appropriate solution, implement it, verify its correctness, and make sure that the software can be maintained in the future.

AI assistants can improve development speed, but developers still need the knowledge and judgment to evaluate what AI produces.

**AI should increase a developer's capabilities, not eliminate the developer's understanding.**

---

## References

- Borg, M., Hewett, D., Hagatulah, N., Couderc, N., Söderberg, E., Graham, D., Kini, U., & Farley, D. (2026). *Echoes of AI: Investigating the downstream effects of AI assistants on software maintainability*. Empirical Software Engineering, 31, Article 161.
- Research Paper: https://link.springer.com/article/10.1007/s10664-026-10889-1
- Research Materials and Replication Repository: https://github.com/codescene-research/echoes-of-ai-emse-2025


