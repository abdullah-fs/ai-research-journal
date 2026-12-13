# Research 07: The Impact of LLM-Assistants on Software Developer Productivity

## 1. Research Information

- **Title:** The Impact of LLM-Assistants on Software Developer Productivity: A Systematic Review and Mapping Study
- **Authors:** Amr Mohamed, Maram Assi, Mariam Guizani
- **Published:** 2026
- **Journal:** ACM Transactions on Software Engineering and Methodology (TOSEM)
- **Research Type:** Systematic Literature Review and Mapping Study
- **Research Field:** Artificial Intelligence and Software Engineering
- **Primary Studies Analyzed:** 39
- **Study Period:** January 2014 – December 2024

**Research Paper:** https://doi.org/10.1145/3809494

**Open Access:** https://arxiv.org/abs/2507.03156

---

## 2. Research Objective

The main objective of this research is to understand how Large Language Model (LLM) assistants affect software developer productivity.

The researchers investigate whether AI assistants improve development efficiency, code quality, developer satisfaction, communication, and overall software development performance.

Examples of LLM assistants include:

- ChatGPT
- GitHub Copilot
- Other AI-powered coding assistants

The research also investigates the challenges and risks of integrating AI into software development.

## 3. Research Questions

The researchers developed four main research questions.

### RQ0: Characteristics of Existing Research

What are the characteristics of existing studies investigating the impact of LLM assistants on software developer productivity?

### RQ1: Research Methodologies

What research methods, procedures, and measurement techniques are used to evaluate AI's impact on developer productivity?

### RQ2: Impact on Developer Productivity

What are the positive and negative effects of LLM assistants on software developers?

### RQ3: Productivity Measurement

Which productivity dimensions are investigated, and how do they relate to the SPACE framework?

---

## 4. Research Methodology

This research is a Systematic Literature Review (SLR) and Mapping Study.

The authors did not conduct a new coding experiment with their own developer groups. Instead, they systematically collected, evaluated, and analyzed previously published research studies.

### Research Selection Process

1. Researchers searched six major academic databases.
2. They initially identified 9,756 research records.
3. After removing duplicates, 8,953 records remained.
4. Title and abstract screening reduced the collection to 228 papers.
5. Full-text screening and additional study identification were performed.
6. The researchers evaluated the quality of the selected studies.
7. The final review included 39 primary research studies.

### Six Research Databases

- ACM Digital Library
- IEEE Xplore
- ScienceDirect
- Web of Science
- Scopus
- SpringerLink

### Research Evaluation

The authors examined existing studies using different research methods, including:

- Laboratory experiments
- Field studies
- Field experiments
- Surveys
- Interviews
- Observational studies

**Important:** The experiments described in this review were conducted by the original researchers of the included studies, not by the authors of this review.

---

## 5. Understanding Developer Productivity

Developer productivity is not simply about writing more code or completing tasks faster.

It includes several factors:

- Development speed
- Code quality
- Developer satisfaction
- Mental workload
- Team communication
- Collaboration
- Overall development efficiency

The researchers use the SPACE framework to understand these different dimensions.

## 6. SPACE Framework

SPACE is a framework for measuring software developer productivity through five dimensions.

| Dimension | Meaning |
|---|---|
| S – Satisfaction and Well-being | How satisfied and comfortable developers feel |
| P – Performance | Quality and effectiveness of development outcomes |
| A – Activity | Observable development activities such as commits and pull requests |
| C – Communication and Collaboration | How developers communicate and work together |
| E – Efficiency and Flow | How effectively developers complete their work |

### Important Findings

- 90% of studies examined at least two SPACE dimensions.
- Only 15% examined more than three dimensions.
- Satisfaction, Performance, and Efficiency received the most attention.
- Communication and Activity received less research attention.

**Key Lesson:** Developer productivity cannot be measured using coding speed or lines of code alone.

---

## 7. Positive Effects of AI on Software Development

The researchers identified several benefits of using LLM assistants.

### 7.1 Faster Software Development

AI assistants can help developers complete certain programming tasks faster.

Examples:

- Generating code.
- Providing code suggestions.
- Explaining programming concepts.
- Reducing development time.
- Helping developers maintain their workflow.

Some included experiments reported reduced task completion times.

### 7.2 Reduced Code Searching

Developers traditionally search documentation, Google, and Stack Overflow to find solutions.

AI assistants can provide direct explanations and code examples.

Benefits:

- Faster information retrieval.
- Easier discovery of unfamiliar APIs.
- Less time spent searching for solutions.
- Better support during development.

However, developers still need to verify AI-generated information.

### 7.3 Automation of Repetitive Tasks

AI can automate several routine development activities.

Examples:

- Boilerplate code generation.
- Basic CRUD operations.
- Unit test generation.
- Documentation writing.
- Repetitive coding tasks.

This allows developers to spend more time on complex engineering problems.

### 7.4 Knowledge Acquisition

AI assistants can help developers understand unfamiliar technologies.

Examples:

- Learning new programming frameworks.
- Understanding existing code.
- Explaining error messages.
- Learning unfamiliar APIs.
- Exploring alternative solutions.

One included study reported that 75% of its survey respondents found ChatGPT helpful for learning.

### 7.5 Support for Code-Adjacent Tasks

AI assistance extends beyond writing code.

It can help with:

- Software requirements.
- Technical documentation.
- Project planning.
- Idea generation.
- Quality assurance.
- Meeting notes and technical communication.

### 7.6 Reduced Task Initiation Time

Developers can use AI to generate initial project structures, code scaffolding, and implementation ideas.

This can reduce the effort required to start a new project.

### 7.7 Code Quality Improvement

Some included studies reported improvements in code quality with AI assistance.

However, these improvements were not consistent across all studies.

### 7.8 Debugging Support

AI can help developers:

- Understand error messages.
- Identify possible bugs.
- Suggest solutions.
- Understand unfamiliar code.
- Troubleshoot development problems.

---

## 8. Negative Effects and Risks of AI

The research also identifies important risks associated with AI-assisted software development.

### 8.1 Failure to Meet Requirements

AI-generated solutions do not always satisfy functional and non-functional requirements.

Common problems:

- Incorrect implementation.
- Missing requirements.
- Incomplete solutions.
- Irrelevant suggestions.
- Unnecessary code.

Developers must validate AI-generated solutions against actual project requirements.

### 8.2 Over-Reliance and Cognitive Offloading

Cognitive offloading means transferring thinking and problem-solving responsibilities to external tools.

For example:

1. A developer encounters a programming problem.
2. Instead of understanding the problem, they immediately ask AI.
3. They copy the generated solution.
4. They use the code without understanding it.

Excessive dependence on AI may reduce independent problem-solving and critical thinking.

The researchers highlight this as an important concern, especially for students and novice developers.

### 8.3 Code Quality Problems

AI-generated code may contain:

- Bugs.
- Security vulnerabilities.
- Inefficient implementations.
- Incorrect logic.
- Deprecated libraries.
- Unnecessary complexity.

AI-generated code must be reviewed, tested, and validated before integration.

### 8.4 Disruption of Developer Flow

AI tools can interrupt developers through:

- Unwanted code suggestions.
- Too many notifications.
- Verbose responses.
- Switching between different interfaces.
- Slow or irrelevant suggestions.

AI does not automatically make every development workflow more efficient.

### 8.5 Reduced Team Collaboration

Excessive reliance on AI may reduce communication between developers.

Potential problems:

- Less knowledge sharing.
- Reduced discussions between team members.
- Fewer interactions through traditional help channels.
- Reduced opportunities for collaborative problem-solving.

AI should support teamwork rather than replace human collaboration.

---

## 9. Important Research Evidence

The review discusses several findings from its included studies.

| Finding | Reported Result |
|---|---|
| Pension website development case study | Effort decreased from 75 to 22 person-days |
| Controlled experiments | Efficiency gains of 21%–45%, depending on task |
| Developer learning study | 75% found ChatGPT helpful for learning |
| Code scaffolding experiment | 55% primarily used AI for initial code scaffolding |
| AI-assisted code generation benchmark | Correctness ranged from 31.1% to 65.2% in one study |
| Human-bot team study | Higher productivity was reported across analyzed team sizes |

**Important:** These numbers come from different studies included in the review. They are not results of one experiment conducted by the review authors.

They should not be interpreted as universal productivity improvements.

---

## 10. Major Research Limitations

The researchers identify several limitations in the existing evidence.

1. Many studies are exploratory.
2. Research methods and productivity measurements vary.
3. Long-term effects of AI assistance remain insufficiently understood.
4. Team-level productivity requires more investigation.
5. Communication and Activity dimensions are underexplored.
6. Code quality results are inconsistent.
7. More real-world and longitudinal research is needed.

### Why Longitudinal Research Matters

A short experiment may show that AI helps developers complete a task faster.

However, it cannot necessarily explain whether using AI for several years affects:

- Programming skills.
- Independent problem-solving.
- Software quality.
- Developer experience.
- Team collaboration.

Longitudinal studies can help investigate these long-term effects.

---

## 11. Recommendations for Software Developers

Based on the research findings, developers should:

1. Use AI to automate repetitive tasks.
2. Understand AI-generated code before using it.
3. Maintain strong programming fundamentals.
4. Practice independent problem-solving.
5. Review and test generated code.
6. Learn software architecture and system design.
7. Maintain communication and collaboration skills.
8. Understand the limitations of AI tools.

**The goal should be to use AI effectively without becoming dependent on it.**

---

## 12. Critical Analysis

### What Does This Research Tell Us?

AI assistants are changing how developers perform software development tasks.

They can reduce repetitive work, improve access to technical information, and accelerate certain development activities.

However, faster development does not automatically mean better software.

A developer still needs to understand requirements, make technical decisions, evaluate code quality, and take responsibility for the final product.

### Important Questions for Future Research

- Will AI reduce the demand for junior software developers?
- How will AI affect software engineering careers?
- Will developers lose problem-solving skills through excessive AI use?
- How will software engineering teams change?
- Will AI increase software development productivity in the long term?
- Which skills will become more important for future software engineers?

These questions require additional empirical research.

---

## 13. Final Conclusion

The research concludes that LLM assistants offer important opportunities to improve software developer productivity.

They can accelerate development, reduce code searching, automate repetitive tasks, support learning, and assist with different software engineering activities.

However, they also introduce risks such as over-reliance, cognitive offloading, code quality problems, workflow interruptions, and reduced team collaboration.

The impact of AI depends on how developers use these tools and how productivity is measured.

**The most important conclusion is that AI-assisted development should focus on improving overall software engineering outcomes, not simply increasing coding speed.**

---

## 14. Personal Learning Takeaways

My understanding from this research:

1. AI is a tool that can improve software development efficiency.
2. Writing code faster does not necessarily mean becoming a better software engineer.
3. Programming fundamentals remain important.
4. Developers must understand and verify AI-generated code.
5. Critical thinking and problem-solving should not be replaced by AI.
6. Communication and teamwork remain essential.
7. Future software engineers need both engineering knowledge and AI skills.

### My Perspective

I believe AI should work as an assistant rather than a replacement for independent thinking.

A developer who understands programming fundamentals, software architecture, debugging, and problem-solving can use AI more effectively than someone who only depends on generated code.

**My goal is to become a Software Engineer who understands how to build software, solve real-world problems, and use AI responsibly.**

---

## 15. Research References

**Primary Research Paper**

Mohamed, A., Assi, M., & Guizani, M. (2026). *The Impact of LLM-Assistants on Software Developer Productivity: A Systematic Review and Mapping Study.*

- DOI: https://doi.org/10.1145/3809494
- Preprint: https://arxiv.org/abs/2507.03156
- Supplementary research data: https://zenodo.org/records/18489222

**Research Folder:** Research-07-Impact-of-LLM-Assistants-on-Developer-Productivity

**Research Series:** AI and Software Engineering
