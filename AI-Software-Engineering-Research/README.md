# AI × Software Engineering Research

## Research Overview

This research project explores how Artificial Intelligence is transforming software engineering, developer productivity, code quality, maintainability, and the skills required from future software engineers.

The central research question is:

**How is AI changing the way software developers work, and what skills will software engineers need to remain effective in an AI-driven future?**

### Research Papers

| Study | Research Paper | Main Focus |
|---|---|---|
| Preliminary Study | The Impact of AI on Developer Productivity: Evidence from GitHub Copilot | AI and coding productivity |
| Day 01 | Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability | AI and maintainability |
| Day 02 | The Impact of AI Coding Assistants on Software Engineering: A Longitudinal Study | AI and developer experience |

---

# Preliminary Study: The Impact of AI on Developer Productivity: Evidence from GitHub Copilot

## 1. Research Information

- **Authors:** Sida Peng, Eirini Kalliamvakou, Peter Cihon, Mert Demirer
- **Year:** 2023
- **Platform:** arXiv
- **Paper:** https://arxiv.org/abs/2302.06590
- **Research Type:** Controlled Experiment

**Note:** This is an arXiv preprint. It should not automatically be described as a peer-reviewed journal publication.

## 2. Introduction

AI coding assistants promise to improve developer productivity by helping programmers write code faster and complete programming tasks more efficiently.

GitHub Copilot is an AI pair programmer that suggests code based on the developer's current context.

However, the researchers wanted to investigate whether access to an AI coding assistant could actually improve the time required to complete a programming task.

The main research question was:

**Can developers complete programming tasks faster when using GitHub Copilot?**

## 3. Research Methodology

The researchers conducted a controlled experiment between May 15 and June 20, 2022.

- 95 professional programmers were recruited through Upwork.
- Participants were randomly assigned to treatment and control groups.
- The treatment group received access to GitHub Copilot.
- The control group completed the task without Copilot.
- Both groups could use resources such as web search and Stack Overflow.

### Assigned Task

Participants were asked to implement an HTTP server in JavaScript as quickly as possible.

The implementation was evaluated using 12 automated tests.

A successful solution had to pass all 12 tests.

## 4. Main Findings

### 4.1 Faster Task Completion

The treatment group completed the task approximately **55.8% faster** than the control group.

| Group | Average Completion Time |
|---|---:|
| GitHub Copilot | 71.17 minutes |
| Control Group | 160.89 minutes |

This result suggests that AI coding assistance can significantly reduce the time required for certain programming tasks.

### 4.2 Task Success Rate

The Copilot group had an approximately 7-percentage-point higher success rate.

However, this difference was not statistically significant.

Therefore, the study provides stronger evidence for faster completion than for improved task success.

### 4.3 Different Effects Across Developers

The researchers also observed differences in the effects of Copilot across developer groups.

Some groups, including less experienced developers, showed promising productivity improvements.

However, these subgroup observations should be interpreted cautiously.

## 5. Important Limitations

1. **Single Task:** The experiment focused on implementing one JavaScript HTTP server.
2. **Limited Context:** A small standardized task cannot represent every type of real-world software development.
3. **No Long-Term Measurement:** The study did not establish the long-term effects of AI assistance.
4. **Code Quality:** It did not comprehensively measure long-term maintainability or security.
5. **Productivity Definition:** Faster task completion does not necessarily mean better overall software engineering productivity.

## 6. Critical Analysis

This study provides evidence that AI coding assistants can help developers complete certain tasks faster.

However, software engineering is not limited to writing code quickly.

Developers must also understand requirements, identify problems, design solutions, debug errors, test implementations, and maintain software.

A faster implementation is valuable only when the resulting software also meets its functional and quality requirements.

### Practical Example

Imagine a developer building a REST API using Node.js and Express.

GitHub Copilot can generate routes, controllers, and repetitive code quickly.

However, the developer still needs to understand:

- How API routes work.
- How authentication is implemented.
- How errors are handled.
- How data is stored.
- How the implementation should be tested.

AI can accelerate implementation, but technical understanding remains important.

## 7. Key Takeaway

**AI coding assistants can improve the speed of completing programming tasks, but faster coding alone does not establish better overall software engineering performance.**

---

# Day 01: Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability

## 1. Research Information

- **Authors:** Markus Borg, Dave Hewett, Nadim Hagatulah, Noric Couderc, Emma Söderberg, Donald Graham, Uttam Kini, Dave Farley
- **Journal:** Empirical Software Engineering
- **Published:** June 9, 2026
- **Volume:** 31
- **Article Number:** 161
- **DOI:** https://doi.org/10.1007/s10664-026-10889-1
- **Paper:** https://link.springer.com/article/10.1007/s10664-026-10889-1
- **Research Type:** Preregistered, Two-Phase Controlled Experiment

## 2. Introduction

AI coding assistants such as GitHub Copilot, ChatGPT, and Cursor are changing software development.

Previous research has reported productivity improvements, but an important question remains:

**Does AI-assisted development make software easier or harder for other developers to maintain in the future?**

A developer may use AI to generate code and complete a feature quickly.

However, another developer might later need to understand, modify, debug, or extend that code.

The researchers wanted to investigate whether AI-assisted code creates any downstream maintainability problems.

## 3. What Is Software Maintainability?

Software maintainability refers to how effectively and efficiently software can be modified, corrected, adapted, and improved.

Maintainable software should be understandable and manageable when future changes are required.

Important maintainability characteristics include:

1. **Modularity:** Software is divided into manageable components.
2. **Reusability:** Components can be reused in different parts of a system.
3. **Analyzability:** Developers can understand the structure and behaviour of software.
4. **Modifiability:** Changes can be implemented without introducing unnecessary problems.
5. **Testability:** Software can be tested effectively.

### Daily-Life Example

Imagine a university attendance system.

A developer initially creates the application with student registration and attendance features.

Later, another developer needs to add an attendance report feature.

If the original code is well-structured and understandable, the new developer can implement the change more easily.

If the code is unnecessarily complicated, understanding and modifying it may take considerably more effort.

This is why maintainability matters.

## 4. Important Concepts

### Technical Debt

Technical debt refers to implementation decisions that make development easier in the short term but potentially increase future development and maintenance costs.

**Example:** Writing duplicated code instead of creating a reusable function.

### Code Smells

Code smells are patterns in source code that may indicate potential design or maintainability problems.

Examples include:

- Duplicate code.
- Long functions.
- Unnecessary complexity.
- Poorly structured classes.
- Excessive dependencies.

### Code Bloat

Code bloat refers to unnecessary code, files, comments, or logic that make a codebase larger without providing meaningful value.

### Cognitive Debt

Cognitive debt is a potential long-term concern in which developers offload too much thinking and problem-solving to AI tools.

This may reduce opportunities to develop deep understanding and independent technical reasoning.

Importantly, cognitive debt is discussed as a potential risk, not an experimentally established outcome of this study.

## 5. Research Objectives

The researchers focused on two major questions:

1. Can developers evolve AI-assisted code more efficiently than code written without AI?
2. Does AI-assisted code result in better or worse quality when another developer modifies it?

The central concern was not simply how quickly the original developer could write code.

It was how easily another developer could continue working on that code.

## 6. Research Methodology

The researchers conducted a two-phase preregistered controlled experiment.

### Phase 1: Feature Development

Participants were divided into two groups.

- AI group: Developers used AI coding assistants.
- Control group: Developers worked without AI coding assistants.

Participants were asked to add a feature to a Java Spring Boot application called RecipeFinder.

### Phase 2: Manual Code Evolution

New developers were given the solutions created in Phase 1.

They had to modify and extend those solutions without AI assistance.

This allowed researchers to examine whether code created with AI was easier or harder for another developer to maintain.

### Participants

- Total participants: 151.
- Professional developers: 95.4%.
- Phase 2 randomized comparison: 75 participants.

## 7. Measurements

The researchers used several measurements:

### 7.1 Task Completion Time

How long did developers take to complete the assigned programming task?

### 7.2 CodeHealth

CodeHealth is a CodeScene metric used to evaluate code-level maintainability.

It uses detected code smells and file-level characteristics to calculate a score.

### 7.3 Test Coverage

How much of the code was covered by automated tests?

### 7.4 SPACE Framework

SPACE is a framework for understanding developer productivity through five dimensions:

- Satisfaction and well-being.
- Performance.
- Activity.
- Communication and collaboration.
- Efficiency and flow.

## 8. Main Findings

### 8.1 AI Improved Initial Development Speed

In Phase 1, developers using AI completed their tasks with a median completion time reduction of approximately **30.7%**.

Habitual AI users showed an estimated **55.9% speedup**.

This supports the idea that AI can accelerate feature development.

### 8.2 No Significant Difference in Manual Evolution Time

In Phase 2, researchers found no statistically significant difference in the time required to evolve AI-assisted and non-AI-assisted code.

The reported median completion times were:

| Code Type | Median Time |
|---|---:|
| AI-assisted code | 136 minutes |
| Non-AI-assisted code | 173 minutes |

The difference was not statistically significant (p = 0.56).

This does not prove that both types of code are exactly equivalent. It means the experiment did not detect a statistically reliable difference.

### 8.3 CodeHealth

The overall CodeHealth results were:

| Group | CodeHealth |
|---|---:|
| AI-assisted | 8.49 |
| Non-AI-assisted | 8.44 |

The difference was not statistically significant (p = 0.24).

Bayesian analysis suggested a possible small positive signal among habitual AI users, but the evidence was uncertain.

### 8.4 Test Coverage

Both groups had a median test coverage of approximately 70%.

No statistically significant difference was detected (p = 0.49).

### 8.5 Developer Experience

The researchers did not find a systematic maintainability advantage or disadvantage from AI-assisted development within the scope of their experiment.

## 9. Potential Negative Impacts and Future Risks

The paper discusses several concerns that deserve further investigation.

1. **Code Bloat:** Excessive AI-generated code may unnecessarily increase codebase size.
2. **Duplicate Logic:** AI may generate repeated implementations instead of reusable solutions.
3. **Unnecessary Comments:** Excessive or low-value comments can increase maintenance overhead.
4. **Code Complexity:** Generated implementations may sometimes introduce unnecessary complexity.
5. **Cognitive Debt:** Excessive delegation of mental effort to AI may reduce opportunities for independent thinking.
6. **Maintainability Backlash:** Some patterns of excessive AI use could create future maintenance problems.

These points should not be presented as proven negative outcomes of the experiment. They are concerns and potential risks discussed by the researchers.

## 10. Research Limitations

1. The experiment focused on a relatively small Java Spring Boot application.
2. The study examined short-term development and code evolution.
3. Phase 2 included only 75 participants.
4. The participant sample had a substantial gender imbalance.
5. The experiment did not provide a comprehensive security evaluation.
6. It did not empirically evaluate the latest generation of autonomous coding agents.
7. Non-significant results do not prove that no effect exists.

## 11. Critical Analysis

This research provides an important distinction between development speed and long-term software quality.

AI-assisted development was faster in Phase 1, but the researchers did not detect a significant maintainability disadvantage in Phase 2.

This means we should avoid automatically assuming that AI-generated code is always harder to maintain.

At the same time, the results do not prove that every AI-generated codebase is maintainable.

### Practical Example

Suppose a developer asks AI to create an authentication system using Node.js, Express, and MongoDB.

AI generates:

- User model.
- Signup API.
- Login API.
- Password hashing.
- JWT authentication.

The developer may complete the initial implementation quickly.

However, another developer must still be able to understand the structure, modify authentication logic, add features, and fix bugs.

The quality of the resulting code matters beyond the initial development speed.

## 12. Key Takeaway

**AI can accelerate initial software development, but its long-term maintainability impact must be evaluated through actual code evolution and maintenance work.**

---

# Day 02: The Impact of AI Coding Assistants on Software Engineering: A Longitudinal Study

## 1. Research Information

- **Authors:** Annie Vella and Kelly Blincoe
- **Institution:** University of Auckland, New Zealand
- **Journal:** ACM Transactions on Software Engineering and Methodology
- **Year:** 2026
- **DOI:** https://doi.org/10.1145/3861343
- **Paper:** https://kblincoe.github.io/publications/2026_TOSEM_ai_longitudinal.pdf
- **arXiv:** https://arxiv.org/abs/2605.23135
- **Research Type:** Longitudinal Mixed-Methods Study

## 2. Introduction

AI coding assistants such as GitHub Copilot, Cursor, ChatGPT, and Claude are becoming part of everyday software development.

These tools can generate code, explain errors, suggest implementations, and assist developers with unfamiliar technologies.

However, the researchers wanted to investigate a broader question:

**How are AI coding assistants changing the way software engineers work and experience their jobs?**

Instead of studying only code quality or task completion speed, the researchers focused on:

- Developers' task focus.
- Developer experience.
- Perceived productivity.
- Changes in software engineering work over time.

## 3. Research Objectives

The research focused on understanding:

1. How AI changes the amount of time developers spend on different development activities.
2. How AI affects cognitive load, feedback loops, and flow state.
3. Whether developers perceive productivity improvements.
4. How developer experiences change over six months.

## 4. Research Methodology

Researchers used a longitudinal mixed-methods approach.

This combines quantitative survey data with qualitative responses.

### Survey Timeline

**October 2024 — First Survey**

- 158 eligible professional developers.

**April 2025 — Second Survey**

- 101 eligible developers.

**Matched Participants**

- 95 developers completed both surveys.

The six-month gap allowed researchers to compare the experiences of the same developers over time.

### Research Approach

- Quantitative data: Survey percentages and statistical comparisons.
- Qualitative data: Developers' descriptions and experiences.

This was a survey-based study, not a randomized controlled experiment.

Therefore, its findings describe reported experiences and associations rather than proving that AI directly caused every observed change.

## 5. AI Coding Tools Used

Participants reported using several AI tools.

Some of the commonly reported tools included:

- ChatGPT.
- GitHub Copilot.
- Claude.
- Cursor.
- Gemini.

The study also found that developers changed their combination of AI tools over time.

Among matched participants, 82% changed their AI tool combinations during the six-month period.

The average number of tools used increased from 1.9 to 2.9.

This suggests that developers were exploring different AI tools rather than necessarily relying on a single assistant.

## 6. Main Finding 1: Creation-to-Verification Shift

One of the most important findings was a shift in developer focus from creation activities to verification activities.

### Creation Activities

Activities involved in creating software:

- Writing code.
- Designing implementations.
- Refactoring code.

### Verification Activities

Activities involved in checking software:

- Reviewing code.
- Testing implementations.
- Debugging errors.

### Research Results

- 80% of developers in the first survey reported spending less time writing code.
- 82% reported spending less time writing code in the second survey.
- In the second survey, 33% reported spending more time reviewing code.
- 20% reported spending more time testing.

The overall shift from creation toward verification was statistically significant (p = 0.006).

However, individual task changes should not all be treated as statistically significant.

### Practical Example

Imagine a developer building a MERN Stack application.

Previously, the developer might write the authentication system manually.

With AI assistance, the developer can ask AI to generate:

- Signup functionality.
- Login functionality.
- JWT authentication.
- Password hashing.
- API routes.

However, the developer still needs to check:

- Is password handling secure?
- Are JWT tokens verified correctly?
- Are API responses correct?
- Does the implementation meet the project requirements?
- Does the code work with the existing application?

Some implementation effort moves to AI, while developer attention shifts toward verification.

## 7. Main Finding 2: Supervisory Engineering Work

The researchers proposed a new concept called:

**Supervisory Engineering Work**

It describes the work developers perform to direct, evaluate, and correct AI-generated output.

It has three important activities.

### 7.1 Directing

Providing AI with instructions, requirements, and relevant context.

Example:

Asking AI to create a REST API using Node.js and Express with JWT authentication.

### 7.2 Evaluating

Reviewing the generated output and deciding whether it is correct and suitable.

Example:

Checking whether the generated authentication logic properly verifies tokens.

### 7.3 Correcting

Modifying or fixing AI-generated output when it does not meet requirements.

Example:

Adding missing password validation or correcting an incorrect database query.

This concept goes beyond traditional code review because it also includes directing and shaping AI output before and during implementation.

## 8. Main Finding 3: Productivity-Experience Paradox

Another important concept proposed by the researchers was:

**Productivity-Experience Paradox**

It describes a situation in which developers continue reporting productivity improvements while some dimensions of their developer experience deteriorate.

The researchers studied three dimensions of Developer Experience.

### 8.1 Feedback Loops

How quickly developers receive feedback about their work.

Example:

A developer receives an immediate explanation of an error from an AI assistant.

### 8.2 Cognitive Load

The mental effort required to understand and complete a task.

Example:

AI generates a large implementation, and the developer must understand how its different functions work.

### 8.3 Flow State

The ability to maintain concentration and work continuously without unnecessary interruptions.

Example:

Repeatedly switching between prompting AI, reviewing generated code, and correcting mistakes may interrupt concentration.

### Reported Results

| Developer Experience | Q1 Reporting Worse | Q2 Reporting Worse |
|---|---:|---:|
| Feedback loops | 4% | 1% |
| Cognitive load | 7% | 9% |
| Flow state | 10% | 21% |

Among matched participants, the proportion reporting worsened experience in at least one dimension increased from 14% to 27%.

The decline in flow state was noticeable, but the individual cognitive-load and flow-state changes were not statistically significant.

The statistically significant improvement was in feedback loops.

## 9. Main Finding 4: Perceived Productivity

Approximately 84% of developers reported improved productivity in both surveys.

| Productivity Perception | Q1 | Q2 |
|---|---:|---:|
| Improved | 84% | 84% |
| About the same | 15% | 16% |
| Worse | 1% | 0% |

This suggests that positive productivity perceptions remained stable over the six-month period.

However, productivity was self-reported.

The researchers did not directly measure every developer's actual output or objective productivity.

Therefore, 84% means that 84% reported improved productivity, not that AI increased productivity by 84%.

## 10. Main Finding 5: Positive Impacts of AI

Participants reported several benefits.

### 10.1 Routine Work Automation

AI can help generate repetitive code and boilerplate.

Example: Creating repetitive React components.

### 10.2 Faster Debugging

AI can explain error messages and suggest possible solutions.

Example: Understanding an Express API error.

### 10.3 Learning New Technologies

Developers can use AI to understand unfamiliar languages, libraries, and frameworks.

Example: Learning Prisma queries and database schemas.

### 10.4 Understanding Legacy Code

AI can explain unfamiliar codebases and help developers understand existing implementations.

### 10.5 Faster Prototyping

AI can help create an initial version of an application more quickly.

## 11. Main Finding 6: Negative Impacts and Concerns

The research identified several concerns through developers' reported experiences.

1. **Increased Verification Work:** Developers must review and evaluate generated code.
2. **Cognitive Load:** Understanding AI-generated implementations can require mental effort.
3. **Interrupted Flow State:** Repeated prompting and context switching may interrupt concentration.
4. **Learning Concerns:** Developers may receive working solutions without fully understanding the underlying concepts.
5. **Maintainability Concerns:** Participants increasingly identified maintainability as a concern.
6. **Repeated Prompting:** Multiple corrections and prompts may reduce the expected time savings.
7. **Trust Concerns:** Some developers expressed reduced confidence in colleagues' ability to understand code when they knew it had been heavily AI-generated.
8. **Accountability:** Developers remain responsible for the quality and consequences of software they deliver.

These findings include reported experiences and concerns. They do not establish that AI inevitably weakens every developer's programming ability.

## 12. Research Limitations

1. Only 95 developers completed both surveys.
2. Some participants did not continue from the first survey to the second.
3. Productivity and task focus were self-reported.
4. The participant sample had a gender imbalance.
5. A substantial proportion of participants were from New Zealand.
6. The study covered six months rather than many years.
7. AI coding tools continued evolving during and after the research period.
8. Developers who stopped using AI tools were not represented in the continuing-user cohort.

These limitations should be considered when interpreting the findings.

## 13. Critical Analysis

This study suggests that AI is changing not only how quickly developers write code but also how they distribute their attention across software engineering activities.

The developer's role may increasingly involve:

- Understanding requirements.
- Directing AI.
- Evaluating generated implementations.
- Debugging and correcting code.
- Testing software.
- Making technical decisions.

An important distinction is that improved perceived productivity does not automatically mean improved developer experience.

Developers may complete tasks faster while experiencing additional mental effort or interruptions.

### Practical Example

Suppose a developer asks AI to build a complete authentication system.

AI generates the implementation quickly.

But the developer must still understand:

- How authentication works.
- How passwords are stored.
- How tokens are generated and verified.
- How errors are handled.
- How the code fits into the existing architecture.

If the developer only copies and pastes the output, they may finish the immediate task without developing a deeper understanding.

If they use AI to accelerate implementation while studying and verifying the code, they can use the tool without abandoning their learning process.

## 14. Key Takeaway

**AI coding assistants are shifting software engineering work from code creation toward a combination of AI direction, evaluation, correction, and verification. Developers may experience productivity benefits while also facing new challenges related to cognitive load and concentration.**

---

# Cross-Research Comparison

## 1. What Do the Three Studies Tell Us?

| Research Area | Main Finding |
|---|---|
| Coding Productivity | AI can significantly accelerate certain programming tasks. |
| Software Maintainability | No systematic maintainability disadvantage was detected in the tested experiment. |
| Developer Task Focus | Developers report spending less time writing code and shifting toward verification. |
| Developer Experience | Productivity perceptions remained positive, while some experience dimensions showed signs of deterioration. |
| Future Engineering Skills | Technical understanding, verification, and effective AI use remain important. |

## 2. Common Themes

### 2.1 Productivity Is Not the Same as Quality

A developer may generate code quickly, but the software must still satisfy requirements and quality expectations.

### 2.2 Verification Remains Important

AI-generated code should be reviewed, tested, and understood before being accepted.

### 2.3 Technical Understanding Matters

Developers need to understand the technologies and systems they work with.

### 2.4 AI Changes the Developer's Workflow

AI may reduce some implementation effort while introducing more work around directing, reviewing, and correcting generated output.

### 2.5 Long-Term Effects Need More Research

The studies provide useful evidence, but they do not settle every question about future programming skills, maintainability, employment, or cognitive development.

---

# Personal Research Arguments and Critical Questions

The following points represent my own arguments and interpretations based on the research. They should not be presented as experimentally proven conclusions.

## 1. Fundamental Programming Skills

If developers repeatedly delegate programming tasks to AI without understanding the implementation, their opportunities to practise core programming concepts may decrease.

For example, a React developer who always asks AI to write `useState`, `useEffect`, `map()`, and `filter()` may get less practice implementing these concepts independently.

## 2. Problem-Solving Ability

Software engineering requires developers to understand problems, investigate root causes, evaluate different solutions, and consider the complete system.

If developers depend excessively on AI to make these decisions, their independent problem-solving practice may be affected.

## 3. Cognitive Load and Confusion

AI may generate lengthy implementations that require additional time to understand, test, and correct.

Repeated prompting and reviewing can create extra mental effort, particularly when the generated output does not match the developer's requirements.

## 4. AI Should Enhance Skills, Not Replace Them

AI is most useful when developers understand the code and use AI to accelerate smaller tasks, explore solutions, and improve their workflow.

Blindly copying and pasting complete implementations may reduce learning opportunities.

## 5. The Future Software Engineer

A future software engineer should combine three important capabilities:

1. **Fundamental Skills:** Strong programming concepts and problem-solving ability.
2. **In-Depth Understanding:** Knowledge of software architecture, databases, debugging, testing, and system behaviour.
3. **AI Proficiency:** The ability to direct AI, evaluate its output, correct mistakes, and use it effectively.

### Central Argument

**The future belongs to developers who understand software engineering fundamentals and know how to use AI effectively. AI should enhance a developer's capabilities, not replace the fundamental skills that make someone a software engineer.**

---

# Questions for Future Research

1. Does excessive AI assistance affect developers' independent problem-solving abilities over several years?
2. Do developers who frequently use AI retain programming concepts as effectively as developers who practise implementation independently?
3. Does AI reduce the total time required for software development after verification, debugging, and maintenance are included?
4. How does AI affect the quality and security of large production applications?
5. Will AI change the number and types of software engineering roles available in the future?
6. Which software engineering skills will become more important as AI coding agents improve?
7. Can educational approaches help beginners use AI without becoming dependent on generated solutions?

---

# Final Conclusion

The three studies provide different perspectives on the relationship between AI and software engineering.

The GitHub Copilot experiment provides evidence that AI can accelerate certain programming tasks.

The maintainability experiment investigates whether that faster development creates problems for future developers. Within its experimental scope, it does not detect a systematic maintainability disadvantage.

The longitudinal study examines how AI changes developers' work and experiences. It identifies a shift toward verification activities and proposes the concepts of Supervisory Engineering Work and the Productivity-Experience Paradox.

Together, these studies suggest that AI is changing the software development workflow rather than simply replacing the need for software engineering knowledge.

**Final Research Takeaway:**

AI can help developers write code faster, but becoming a strong software engineer still requires understanding problems, mastering technical fundamentals, designing solutions, evaluating implementations, and taking responsibility for software quality.

---

# References

1. Peng, S., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023). *The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.* arXiv:2302.06590. https://arxiv.org/abs/2302.06590

2. Borg, M., Hewett, D., Hagatulah, N., Couderc, N., Söderberg, E., Graham, D., Kini, U., & Farley, D. (2026). *Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability.* Empirical Software Engineering, 31, Article 161. https://doi.org/10.1007/s10664-026-10889-1

3. Vella, A., & Blincoe, K. (2026). *The Impact of AI Coding Assistants on Software Engineering: A Longitudinal Study.* ACM Transactions on Software Engineering and Methodology. https://doi.org/10.1145/3861343

