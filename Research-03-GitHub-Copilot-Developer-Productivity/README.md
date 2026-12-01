# Preliminary Research — GitHub Copilot and Developer Productivity

## 1. Paper Information

**Title:** The Impact of AI on Developer Productivity: Evidence from GitHub Copilot

**Authors:**
- Sida Peng
- Eirini Kalliamvakou
- Peter Cihon
- Mert Demirer

**Published:** February 2023  
**Research Type:** Controlled Experiment  
**Research Area:** AI in Software Engineering

**Paper Link:** https://arxiv.org/abs/2302.06590

---

## 2. Research Objective

The main purpose of this study was to understand whether an AI coding assistant can improve developer productivity.

The researchers wanted to answer this question:

> Does GitHub Copilot help developers complete programming tasks faster?

They also investigated whether the productivity benefits were different for developers with different levels of experience and backgrounds.

---

## 3. What Is GitHub Copilot?

GitHub Copilot is an AI-powered coding assistant.

It can:
- Suggest code while developers are writing.
- Complete lines of code.
- Generate functions.
- Help developers write code using natural language instructions.

In this study, Copilot was used as an AI pair programmer.

An AI pair programmer works alongside a developer and provides code suggestions during programming.

---

## 4. Research Methodology

The researchers conducted a controlled experiment.

A controlled experiment compares groups under specific conditions to understand the effect of a particular factor.

### Participants

- 95 professional programmers were recruited through Upwork.
- Participants were randomly divided into two groups.
- 45 developers were assigned to the treatment group.
- 50 developers were assigned to the control group.

The experiment was conducted from May 15 to June 20, 2022.

### Treatment Group

The treatment group had access to GitHub Copilot.

They received a short video explaining how to use the tool.

### Control Group

The control group did not have access to GitHub Copilot.

However, they were allowed to use normal resources such as:
- Google Search
- Stack Overflow
- Other internet resources

This made the comparison more realistic because developers were not restricted from using their usual programming resources.

### Programming Task

Both groups were asked to implement an HTTP server using JavaScript.

An HTTP server receives requests from clients and sends responses.

For example, when a browser requests a webpage, an HTTP server processes the request and returns the response.

Participants were asked to complete the task as quickly as possible.

### How Was the Task Evaluated?

The researchers used GitHub Classroom to provide the coding task.

Each participant received a private GitHub repository containing starter code and the task instructions.

The repository included 12 tests to check whether the submitted code was correct.

Participants could submit their code multiple times.

The researchers measured the time from repository creation until the first submission that passed all 12 tests.

---

## 5. Research Metrics

The researchers used two main metrics.

### A. Task Completion Time

This measured how long developers took to complete the programming task successfully.

A lower completion time meant the developer completed the task faster.

### B. Task Success Rate

This measured the percentage of participants in each group who successfully completed the task.

These metrics helped the researchers measure both speed and task completion.

---

## 6. Main Findings

### Finding 1: GitHub Copilot Helped Developers Complete the Task Faster

The Copilot group completed the task approximately **55.8% faster** than the control group.

| Group | Average Completion Time |
|---|---:|
| Copilot Group | 71.17 minutes |
| Control Group | 160.89 minutes |

This means developers with Copilot completed the task in much less time on average.

The result was statistically significant.

The reported 95% confidence interval for the improvement was 21% to 89%.

### Finding 2: Task Success Rate Was Slightly Higher

The Copilot group had a task success rate approximately 7 percentage points higher than the control group.

However, this difference was not statistically significant.

This means the researchers could not confidently conclude that Copilot improved the success rate in this experiment.

### Finding 3: Less Experienced Developers Benefited More

The study found that developers with less professional programming experience benefited more from Copilot.

This suggests that AI coding assistants may help developers who are still building their programming skills.

### Finding 4: Developers Who Coded More Hours Benefited More

Developers who spent more hours programming per day also showed greater productivity benefits.

One possible explanation is that developers who code frequently may have more opportunities to use AI suggestions during their work.

### Finding 5: Older Developers Also Showed Greater Benefits

The researchers found greater benefits among developers aged 25 to 44 compared with younger participants in their study.

This result should be interpreted carefully because the experiment had a relatively small sample.

### Finding 6: Developers Underestimated Their Productivity Gain

Participants estimated that Copilot improved their productivity by around 35%.

However, the measured improvement was 55.8%.

This suggests that developers may not accurately estimate how much time an AI assistant saves them.

---

## 7. What Do These Findings Mean?

The results provide evidence that AI coding assistants can improve developer productivity.

GitHub Copilot helped developers complete a specific programming task faster.

The findings also suggest that AI coding assistants may be useful for less experienced developers.

However, faster coding does not automatically mean better software.

A developer may write code quickly but still need to:
- Review the generated code.
- Fix bugs.
- Improve code quality.
- Check security.
- Maintain the code in the future.

Therefore, productivity should not be measured only by the speed of writing code.

---

## 8. Limitations of the Study

### Limitation 1: Small Sample Size

The experiment recruited 95 developers, but the completion-time analysis was based on participants who completed the task.

A larger sample would provide stronger evidence.

### Limitation 2: Only One Programming Task

The participants were asked to implement one JavaScript HTTP server.

Real software development includes many different tasks, such as:
- Building user interfaces.
- Debugging.
- Maintaining large codebases.
- Reviewing code.
- Designing software architecture.

The results may not apply equally to all these tasks.

### Limitation 3: Short-Term Experiment

The experiment measured productivity during a single task.

It did not investigate whether developers would experience the same benefits after using Copilot for several months or years.

### Limitation 4: Code Quality Was Not Measured

The study focused on task completion time and task success.

It did not measure whether the generated code was:
- Easy to maintain.
- Secure.
- Readable.
- Efficient.
- Well structured.

This is an important limitation because faster code generation may not always produce better software.

### Limitation 5: Results May Not Represent Every Developer

The participants were professional programmers recruited through Upwork.

The results may not directly represent:
- Complete beginners.
- University students.
- Developers working in large teams.
- Developers working on complex production systems.

### Limitation 6: The Experiment Used an Older Version of Copilot

The experiment was conducted in 2022.

AI coding tools have changed significantly since then.

Therefore, the results should be understood in the context of the tool and experiment used at that time.

---

## 9. Critical Analysis

This paper provides useful evidence because it uses a controlled experiment instead of relying only on developers' opinions.

The researchers randomly assigned participants to two groups, which helped them compare developers with and without Copilot.

The study also used automated tests and repository timestamps to measure task completion.

However, the experiment focused mainly on speed.

It did not show whether Copilot-generated code was better, safer, or easier to maintain.

The 55.8% productivity improvement is an important result, but it should not be interpreted as a guarantee that every developer will become 55.8% more productive in real-world software projects.

The result applies to the specific task and experimental conditions of this study.

**My critical observation:** AI coding assistants may reduce the time needed to produce code, but software engineering also requires understanding, testing, reviewing, and maintaining that code.

---

## 10. Connection to My Research

This paper is important for my AI Software Engineering research because it provides early experimental evidence about the productivity benefits of AI coding assistants.

It helps establish the positive side of AI-assisted development.

However, productivity is only one part of software engineering.

My research will also investigate other questions:

- Does AI-generated code affect software maintainability?
- Does AI-generated code introduce security weaknesses?
- How do developers review and validate AI-generated code?
- Can faster development also produce reliable and maintainable software?

These questions will help build a more complete understanding of AI's impact on software engineering.

---

## 11. Conclusion

This study found that developers with GitHub Copilot completed a JavaScript HTTP-server task 55.8% faster than developers without Copilot.

The results suggest that AI coding assistants can improve productivity, particularly for less experienced developers.

However, the study did not measure long-term productivity, code quality, security, or maintainability.

Therefore, AI coding assistants should be evaluated not only by how quickly they generate code, but also by the quality and reliability of the software they help produce.

---

## 12. Reference

Peng, S., Kalliamvakou, E., Cihon, P., & Demirer, M. (2023).

*The Impact of AI on Developer Productivity: Evidence from GitHub Copilot.*

arXiv:2302.06590

https://arxiv.org/abs/2302.06590
