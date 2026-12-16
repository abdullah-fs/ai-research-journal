# Research 10 – How AI Impacts Skill Formation

## Research Paper Information

- **Title:** How AI Impacts Skill Formation
- **Authors:** Judy Hanwen Shen and Alex Tamkin
- **Year:** 2026
- **Research Area:** Artificial Intelligence, Software Engineering, Human-Computer Interaction
- **Research Type:** Randomized Controlled Experiment
- **Research Status:** arXiv Preprint
- **arXiv ID:** 2601.20245

**Research Paper:** [Read on arXiv](https://arxiv.org/abs/2601.20245)

---

## 1. Introduction

Artificial Intelligence is changing the way software developers write code, solve problems, and learn new technologies.

AI coding assistants such as ChatGPT and GitHub Copilot can help developers:

- Generate code automatically.
- Find and fix programming errors.
- Understand unfamiliar programming concepts.
- Explore different solutions.
- Complete development tasks with AI assistance.

However, an important question arises:

**Does using AI help developers become better programmers, or does it make them dependent on AI?**

For example, a beginner learning React can ask AI to generate a complete component. The component may work correctly, but the developer may not understand its state management, props, or internal logic.

This creates a difference between completing a task and actually learning a skill.

The researchers investigate how AI assistance affects the development of programming skills, especially when developers are learning something unfamiliar.

## 2. Research Problem

Most AI productivity studies focus on how quickly developers complete tasks or how much code they produce.

However, completing a task does not necessarily mean that a developer has learned the underlying concepts.

When developers depend heavily on AI:

- They may spend less time writing code independently.
- They may not understand the logic behind generated solutions.
- They may have fewer opportunities to identify and solve errors.
- They may struggle to maintain or debug code without AI assistance.

**Main Research Problem:**

Understanding whether AI-assisted task completion negatively affects the development of skills required to work independently and supervise AI-generated code.

## 3. Research Objectives

The study aims to:

1. Investigate how AI assistance affects programming skill development.
2. Compare developers learning with AI and without AI.
3. Measure the impact of AI on conceptual understanding.
4. Evaluate code-reading and debugging abilities.
5. Examine whether AI improves task completion speed.
6. Identify AI interaction patterns associated with better or weaker learning outcomes.

## 4. Research Questions

The study focuses on two main questions:

**RQ1:** Does AI assistance improve task completion productivity when new skills are required?

**RQ2:** How does using AI assistance affect the development of new skills?

These questions examine both immediate task performance and the knowledge developers gain during the process.

## 5. Research Methodology

The researchers conducted a randomized controlled experiment to compare developers who used AI with developers who completed programming tasks without AI.

### 5.1 Participants

- Total participants: 52
- AI group: 26 participants
- Control group: 26 participants

### 5.2 Programming Environment

The researchers selected:

- **Programming Language:** Python
- **Library:** Trio
- **AI Assistant:** GPT-4o-based coding assistant

Trio is a Python library used for asynchronous programming and concurrency.

### 5.3 Experimental Groups

| Group | Description |
|---|---|
| AI Group | Participants could use an AI coding assistant. |
| Control Group | Participants completed tasks without AI assistance. |

### 5.4 Experiment Procedure

1. Participants first completed a warm-up programming task.
2. Both groups received tasks involving the unfamiliar Trio library.
3. The AI group could ask the AI assistant questions and request code.
4. The control group solved the tasks independently.
5. Participants completed two coding tasks within a limited time.
6. After coding, both groups completed a knowledge assessment without AI.

### 5.5 Skill Evaluation

Researchers evaluated participants in three main areas:

- **Conceptual Understanding:** Understanding programming concepts and how they work.
- **Code Reading:** Reading existing code and understanding its behavior.
- **Debugging:** Identifying and fixing programming errors.

The final assessment measured what participants had actually learned rather than simply whether their code worked.

## 6. Major Research Findings

### Finding 1: AI Assistance Reduced Skill Development

The AI group achieved lower scores in the final knowledge assessment compared with the control group.

The latest paper version reports a statistically significant reduction in evaluation scores for the AI group.

This indicates that participants who used AI learned fewer of the unfamiliar programming concepts in this experiment.

### Finding 2: No Significant Average Productivity Improvement

Researchers did not find a statistically significant difference in average task completion time between the two groups.

Although the AI group showed a small speed advantage, the difference was not statistically significant.

One possible explanation was that participants spent additional time asking questions, reading AI responses, and understanding generated code.

### Finding 3: Conceptual Understanding Was Affected

The AI group performed worse in understanding the underlying programming concepts.

For example, when learning asynchronous programming, developers need to understand:

- How asynchronous tasks work.
- How concurrency is managed.
- How tasks are organized and executed.
- How errors are handled.

Generating code does not automatically provide this understanding.

### Finding 4: Code Reading Skills Were Affected

Code reading is the ability to understand existing code and explain how it works.

The study found weaker code-reading assessment performance among AI-assisted participants.

This matters because professional developers frequently work with code written by other developers or generated by AI.

### Finding 5: Debugging Skills Were Particularly Affected

Debugging was one of the areas where the researchers observed a substantial performance gap.

Developers need to identify the root cause of errors instead of simply applying a suggested fix.

When AI handles debugging, developers may miss opportunities to practice independent error identification and problem-solving.

**Key Finding:** AI assistance affected skill development without delivering significant average efficiency gains in this experiment.

## 7. Six AI Interaction Patterns

One important contribution of this research is the identification of six different ways developers interacted with AI.

Researchers analyzed participants' interactions to understand why some developers learned more effectively than others.

### Higher-scoring interaction patterns

**1. Generation-Then-Comprehension**

Participants generated code with AI and then asked questions to understand the solution.

**2. Hybrid Code-Explanation**

Participants requested both code generation and explanations.

**3. Conceptual Inquiry**

Participants focused on asking conceptual questions rather than requesting complete solutions.

### Lower-scoring interaction patterns

**4. AI Delegation**

Participants asked AI to generate code and directly accepted the solution.

**5. Progressive AI Reliance**

Participants initially asked questions but increasingly depended on AI for subsequent tasks.

**6. Iterative AI Debugging**

Participants repeatedly asked AI to debug or verify their solutions.

**Important Observation:**

The three higher-scoring patterns involved more cognitive engagement. The lower-scoring patterns involved greater reliance on AI.

These are exploratory patterns from the experiment, not guaranteed outcomes for every developer.

## 8. Why Can Excessive AI Dependence Affect Learning?

The study suggests several possible explanations.

### 8.1 Reduced Independent Practice

When AI generates most of the code, developers get fewer opportunities to practice writing solutions themselves.

### 8.2 Cognitive Offloading

Cognitive offloading means transferring mental work to an external tool instead of doing it independently.

For example, instead of thinking about how to fix an error, a developer immediately asks AI to solve it.

### 8.3 Fewer Debugging Experiences

Making mistakes and correcting them is an important part of programming education.

Developers who solve errors independently can learn why problems happen and how to prevent them.

### 8.4 Less Active Coding Time

AI assistance can shift some time away from coding and toward interacting with AI and understanding its generated responses.

These explanations help interpret the observed results, but they do not prove that every form of AI use damages learning.

## 9. Positive Impacts of AI

1. **Code Generation:** AI can generate code and help developers implement unfamiliar features.
2. **Concept Explanations:** Developers can ask AI to explain difficult programming concepts.
3. **Learning Assistance:** AI can provide guidance while exploring unfamiliar libraries.
4. **Problem Exploration:** AI can help developers consider alternative approaches.
5. **Productivity Potential:** Some AI interaction patterns showed task completion improvements.
6. **Learning Support:** Active engagement with AI explanations can help preserve learning outcomes.

## 10. Negative Impacts and Potential Risks

1. **Reduced Skill Formation:** Heavy AI assistance can reduce learning outcomes.
2. **Weak Conceptual Understanding:** Developers may use code without understanding its underlying logic.
3. **Reduced Code Reading Practice:** Developers may struggle to understand unfamiliar code independently.
4. **Debugging Difficulties:** Excessive AI debugging assistance can limit independent error-solving practice.
5. **Cognitive Offloading:** Developers may transfer too much thinking to AI.
6. **AI Dependency:** Developers may increasingly rely on AI to complete unfamiliar tasks.
7. **Oversight Challenges:** Developers with weaker technical understanding may find it harder to evaluate AI-generated code.

## 11. Productivity vs. Learning

An important lesson from this research is that productivity and learning are two different measurements.

| Productivity | Learning |
|---|---|
| Completing tasks faster | Understanding concepts |
| Generating more code | Knowing how code works |
| Fixing errors quickly | Finding root causes |
| Using AI to finish work | Developing independent skills |

A developer may complete a task successfully without gaining the knowledge required to perform it independently next time.

**Key Lesson:** Completing work with AI does not automatically mean developing expertise.

## 12. Limitations of the Research

Every research study has limitations. This paper also has several.

1. **Small Sample Size:** Only 52 participants took part in the main experiment.
2. **Limited Programming Environment:** The experiment focused on Python and the Trio library.
3. **Short-Term Evaluation:** The study measured immediate learning rather than long-term skill development.
4. **Specific AI Model:** The experiment used a GPT-4o-based assistant.
5. **Limited Tasks:** Participants completed two main coding tasks.
6. **Exploratory Interaction Patterns:** The six interaction groups were relatively small and should be interpreted cautiously.
7. **Limited Generalization:** Results may differ across programming languages, experience levels, AI tools, and real-world development environments.

Therefore, the study does not prove that all AI use harms programming skills. It demonstrates a risk under a particular experimental setup.

## 13. Implications for Future Software Engineers

The research highlights that developers need more than the ability to generate code.

Important skills for the AI era include:

1. **Programming Fundamentals:** Understand programming concepts before depending on AI.
2. **Problem-Solving:** Learn to solve problems independently.
3. **Code Reading:** Understand existing code and unfamiliar implementations.
4. **Debugging:** Identify root causes instead of blindly accepting AI fixes.
5. **Critical Thinking:** Evaluate whether AI-generated solutions are correct.
6. **Software Architecture:** Understand how different parts of a system work together.
7. **AI Literacy:** Learn how to use AI effectively without losing independent skills.
8. **Code Review:** Verify, test, and maintain AI-generated code.

## 14. Practical Example – MERN Stack Development

Consider a developer learning React and Node.js.

| Situation | Better Learning Approach |
|---|---|
| Building a React component | Try implementing it independently first. |
| Learning useEffect | Ask AI to explain its purpose and behavior. |
| Fixing an API error | Investigate the error before requesting help. |
| Building authentication | Understand JWT, middleware, and authorization. |
| Writing MongoDB queries | Understand the query before using generated code. |
| Reviewing AI code | Test it and identify potential problems. |

### Recommended AI Learning Workflow

1. **Understand the Problem:** Identify what you need to build.
2. **Try Independently:** Attempt the implementation before asking AI.
3. **Use AI for Guidance:** Ask for hints, explanations, and alternative approaches.
4. **Understand the Solution:** Read and explain every important part.
5. **Test and Debug:** Verify the code and investigate errors.
6. **Rebuild Independently:** Try implementing the solution again without AI.

## 15. Critical Analysis

In my understanding, this research highlights an important difference between using AI to complete work and using AI to develop technical skills.

AI can save time and provide useful guidance, but developers should not sacrifice their own learning process.

For example, if a beginner asks AI to build a complete MERN application, the application might work, but the beginner may not understand its architecture, authentication, database relationships, or API logic.

However, if the same beginner builds the application step by step, uses AI for explanations, and independently reviews the generated code, AI can become a useful learning partner.

The goal should not be to avoid AI. The goal should be to use it without losing the ability to think and solve problems independently.

## 16. Discussion Questions

1. Can developers become weaker programmers by using AI every day?
2. Should beginners avoid AI while learning programming?
3. Is understanding code more important than writing code in the AI era?
4. Can AI replace traditional programming education?
5. Should universities teach programming differently because of AI?
6. How can developers maintain independent problem-solving skills?
7. Will developers who understand fundamentals have an advantage over developers who only know how to prompt AI?

## 17. Personal Conclusion

AI is changing software development, but programming knowledge and independent thinking remain important.

This research shows that developers who depend heavily on AI may complete tasks without developing the same level of understanding as developers who work independently.

I believe AI should be used as a learning assistant rather than a replacement for learning.

Developers should first understand the problem, attempt a solution, use AI for guidance, and verify the final result.

**My Final Takeaway:**

"Don't just learn how to generate code with AI. Learn how to understand, evaluate, debug, and build software independently."

## 18. Key Takeaways

- AI assistance does not automatically improve learning.
- Productivity and skill development are different outcomes.
- Heavy AI dependence can negatively affect skill formation.
- Conceptual questions and explanations can support learning.
- Independent coding and debugging practice remain important.
- Developers must understand and evaluate AI-generated code.
- The best approach is to combine AI assistance with active thinking.

## 19. References

### Primary Research Paper

Shen, J. H., & Tamkin, A. (2026). *How AI Impacts Skill Formation.*

- [Original Research Paper – arXiv](https://arxiv.org/abs/2601.20245)
- [Research Paper – HTML Version](https://arxiv.org/html/2601.20245)
- [Anthropic Research Explanation](https://www.anthropic.com/research/AI-assistance-coding-skills)

---

## Research 10 – Quick Revision

| Research Aspect | Details |
|---|---|
| Participants | 52 |
| AI Group | 26 |
| Control Group | 26 |
| Programming Language | Python |
| Library | Trio |
| AI Assistant | GPT-4o-based |
| Evaluation Areas | Conceptual understanding, code reading, debugging |
| AI Interaction Patterns | 6 |
| Main Concern | Skill formation and AI dependency |
| Main Lesson | AI productivity is not a shortcut to competence |

**Final Research Lesson:**

AI should help developers become more capable, not more dependent.
