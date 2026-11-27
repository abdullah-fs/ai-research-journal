# Day 01 — AI and Developer Productivity

## Research Paper

**Title:** The Impact of AI on Developer Productivity: Evidence from GitHub Copilot

**Authors:** Sida Peng, Eirini Kalliamvakou, Peter Cihon, Mert Demirer

**Published:** 2023 (arXiv preprint)

**Paper:** https://arxiv.org/abs/2302.06590

---

## 1. Research Question

How does an AI coding assistant affect software developers' productivity?

The study investigates whether developers can complete a programming task faster when using GitHub Copilot compared to developers working without it.

## 2. Background

AI coding assistants, such as GitHub Copilot, use AI models to help developers generate code, complete functions, and solve programming tasks.

However, faster code generation does not necessarily mean that the entire software development process becomes more productive.

Software engineering also involves:

- Understanding requirements
- Designing solutions
- Debugging
- Testing
- Reviewing code
- Maintaining software

This research focuses primarily on measuring the time required to complete a programming task.

## 3. Research Methodology

The researchers conducted a controlled experiment between May 15 and June 20, 2022.

### Participants

- 95 professional programmers
- Participants were recruited through Upwork
- Participants were randomly assigned to treatment and control groups

### Experiment

Participants were asked to implement an HTTP server in JavaScript.

**Treatment group:**
- Had access to GitHub Copilot
- Received a short introduction to the tool

**Control group:**
- Did not have access to GitHub Copilot
- Could use internet search and Stack Overflow

### Evaluation

The task included 12 automated tests.

The researchers measured:

1. **Task Success:** Whether the participant completed the task successfully.
2. **Task Completion Time:** The time required to complete the task, measured using repository creation and the first commit that passed all 12 tests.

## 4. Key Findings

### Productivity Improvement

The treatment group completed the programming task **55.8% faster** than the control group.

| Group | Average Completion Time |
|---|---:|
| With GitHub Copilot | 71.17 minutes |
| Without GitHub Copilot | 160.89 minutes |

The reported 95% confidence interval for the speed improvement was 21% to 89%.

The result was statistically significant (p = 0.0017).

### Task Success

The treatment group had a task success rate approximately 7 percentage points higher than the control group.

However, this difference was not statistically significant.

### Differences Between Developers

The study reported that some groups appeared to benefit more from Copilot, including:

- Less experienced developers
- Developers aged 25–44
- Developers who spent more hours coding each day

These results should be interpreted cautiously because the experiment involved a specific programming task.

## 5. What Does This Research Tell Us?

The experiment provides evidence that GitHub Copilot helped developers complete a particular programming task faster.

However, the result does not mean that:

- Every developer becomes 55.8% more productive.
- Every software project becomes 55.8% faster.
- AI automatically improves software quality.
- AI eliminates the need for software engineers.

The study measured the completion time of one standardized task, not the complete software development lifecycle.

## 6. Limitations

The study has several important limitations:

- It focused on one programming task.
- The task involved implementing an HTTP server in JavaScript.
- It did not represent a large, collaborative software project.
- It did not directly measure long-term maintainability.
- It did not comprehensively evaluate security or code quality.
- The difference in task success rate was not statistically significant.

Therefore, coding speed should not be treated as a complete measure of software engineering productivity.

## 7. My Critical Analysis

### Argument 1: AI Will Not Eliminate the Need for Software Engineers

Even if AI makes software development faster, new problems will continue to emerge.

Software engineers are responsible for understanding real-world problems and developing appropriate solutions.

However, increased productivity could also mean that some companies need fewer developers for certain tasks. At the same time, lower software development costs may create demand for new software and new projects.

Therefore, the long-term effect of AI on employment is still uncertain.

### Argument 2: Developers Should Understand Bugs and Their Root Causes

Developers should not depend entirely on AI to identify and fix bugs.

A better approach is to:

1. Reproduce the bug.
2. Understand the root cause.
3. Use AI to explore possible solutions.
4. Review the generated fix.
5. Test the solution independently.

AI can accelerate debugging, but developers remain responsible for verifying correctness.

### Argument 3: Beginners Should Avoid Overdependence on AI

AI can help beginners learn programming, but copying complete solutions without understanding them may weaken their problem-solving skills.

A better learning approach is:

1. Attempt the problem independently.
2. Ask AI for hints when needed.
3. Understand the suggested solution.
4. Implement it independently.
5. Test and explain the solution without AI.

AI should support learning rather than replace the learning process.

## 8. What Is Software Engineering?

Software engineering is not simply the process of writing code.

Its fundamental purpose is to identify real-world problems, understand their root causes, and develop reliable solutions that make people's lives easier.

A software engineer should be able to:

- Identify the actual problem
- Understand requirements
- Analyze root causes
- Explore possible solutions
- Design and implement a solution
- Test and verify the result
- Improve the solution based on feedback

Programming and AI are tools that help engineers implement solutions.

## 9. Example: University Attendance System

Imagine that a university manages student attendance using paper registers.

### Problem

Teachers spend time recording attendance and calculating attendance percentages manually.

### Root Cause

The process depends on manual recordkeeping and calculation.

### Possible Solution

A digital attendance management system could:

- Store attendance records
- Calculate attendance percentages
- Generate reports
- Reduce repetitive manual work

A possible technology stack could be React, Node.js, Express, and MongoDB.

However, before building the system, the engineer should investigate the actual requirements and determine whether software is the most appropriate solution.

## 10. Problem-Solving Framework

A practical software engineering workflow:

1. Identify the problem.
2. Understand its root cause.
3. Gather requirements.
4. Explore possible solutions.
5. Design the system.
6. Implement the solution using programming and AI tools.
7. Test correctness, security, and reliability.
8. Review the solution.
9. Improve it based on feedback.

AI can assist throughout this process, but the engineer should remain responsible for important decisions and verification.

## 11. Working Hypothesis

As AI automates more coding tasks, software engineers may increasingly focus on:

- Problem identification
- Root-cause analysis
- Requirements engineering
- System design
- Technical decision-making
- Testing and verification
- Complex real-world problem-solving

This is a hypothesis for further research, not a proven prediction.

## 12. Conclusion

This study provides evidence that GitHub Copilot can significantly reduce the time required to complete a specific programming task.

However, software engineering productivity involves much more than writing code quickly.

The long-term value of AI in software engineering should also be evaluated through software quality, maintainability, security, reliability, and the ability to solve real-world problems.

**My key takeaway:**

AI can help developers write code faster, but understanding the problem, making sound decisions, and verifying the solution remain essential responsibilities of a software engineer.

---

## Research Progress

- [x] Abstract
- [x] Introduction
- [x] Study Design
- [x] Main Findings
- [x] Critical Discussion
- [x] Personal Arguments
- [ ] Further study of results and statistical analysis
- [ ] Compare findings with additional research papers
