---
layout: essay
type: essay
title: "AI in Software Engineering: A Tool to Use, Not to Abuse"
date: 2026-12-15
published: true
labels:
  - Reflections
  - AI
  - Software Engineering
  - Quality Assurance
---

## I. Introduction

A semester of software engineering taught me that generating code and developing software are two different things. AI can write a function in seconds, but getting that function to work inside an actual application is another story. I believe AI will never completely replace us humans, or as I jokingly call us, "fleshy bones." We are still responsible for the ideas, decisions, creativity, and quality of the software we build.

Throughout ICS 314, I primarily used ChatGPT to assist me with programming, brainstorming, debugging, documentation, and project management.

My personal philosophy is simple: **AI is a tool to use, not to abuse.** I generally follow what I call the 70/30 model, where 70% of the ideas and decisions come from me, while the remaining 30% comes from AI assistance. This is not an exact measurement but rather a guideline for how I approach development.

My usual development workflow looks like this:

1. **Design:** Come up with an idea and define what the feature should do.
2. **Experiment:** Attempt an implementation and run an initial test.
3. **Consult:** Ask AI for help when I get stuck, or brainstorm with it when I lack ideas.
4. **Verify:** Review the code, test the result, and repeat if necessary.

The final decision is still mine. The 70/30 model is about ownership of ideas, not the percentage of lines of code written by each side.

## II. Personal Experience with AI

### 1. Experience quizzes e.g. E18

For experience assignments, I generally use AI when I encounter technical problems that prevent me from continuing. One example is troubleshooting TypeScript and ESLint configuration. A representative prompt is:

> Why does PowerShell show TypeScript errors, but Visual Studio Code does not?

AI can help identify possible problems with the development environment. However, its suggestions can also create additional problems. I still need to understand how the development tools work instead of blindly copying commands.

### 2. Practice quizzes

For practice quizzes, I prefer to attempt the problem myself before consulting AI. The purpose of a practice quiz is to prepare me for the actual quiz, and relying entirely on AI would defeat that purpose.

A representative prompt would be:

> Explain how this function works and show me a simpler way to implement it.

AI is useful when I encounter unfamiliar syntax or cannot understand why a solution fails. However, repeating the exercise without AI is more effective for developing muscle memory. Getting the correct answer once does not necessarily mean that I have learned how to solve the problem.

### 3. Quizzes

For timed quizzes, I prefer using my existing knowledge and previously prepared notes rather than immediately relying on AI. My personal ranking of resources based on speed is:

1. Muscle memory
2. Collaboration, when permitted
3. Memory
4. Notes
5. Search engines
6. Generative AI

A representative prompt would be:

> Write a TypeScript function that follows these instructions.

Although AI can generate answers quickly, writing a prompt, waiting for a response, reading the generated code, and verifying its accuracy can consume valuable time. The solution might not follow the exact requirements. For familiar problems, I find it more efficient to write the code myself. Any use of AI during a quiz should also follow the instructor's rules.

### 4. Essays

I use AI to help organize my thoughts, improve grammar, and make my writing easier to understand. English is not my first language, so AI can be useful when I have an idea but struggle to express it clearly.

A typical prompt would be:

> Improve the grammar and organization of my essay while keeping my original ideas and writing style.

Even this reflection essay is an example of my approach to AI. I provided my personal opinions first, then used AI to help organize them into the required format. The benefit is that I can communicate my ideas more clearly. The disadvantage is that AI sometimes makes writing sound too formal or generic. I still need to review the result to make sure it represents my actual opinions.

### 5. Final project

The final project, [Manoa Carpool](https://github.com/manoa-carpool/manoa-carpool), was probably the most significant example of my AI usage in ICS 314. I used AI to assist with feature planning, coding, debugging, deployment, database configuration, and GitHub issue management.

I was responsible for working on our Vercel deployment. During development, I encountered an error where PrismaClient was not recognized during the production build. I provided AI with the following error:

```text
Module '"@prisma/client"' has no exported member 'PrismaClient'.
```

AI helped me investigate possible problems with Prisma Client generation and the deployment configuration.

I also used AI when developing the ride detail page. My original idea was to place an interactive map at the top of the page, followed by information about the driver, vehicle, departure time, and available seats. One of my actual prompts was:

> I like the map on top.

I provided the existing code and continued refining the implementation. AI was also useful for organizing proposed features, including cancellation penalties, user reporting, blocking users, and administrative actions. However, these features still required discussion and agreement among team members.

The main benefit was that AI reduced the time needed to investigate problems and develop initial implementations. The disadvantage was that AI did not always understand our entire codebase, dependencies, or the work being performed by other team members.

### 6. Learning a concept / tutorial

I used AI to better understand software engineering tools and concepts such as Git, TypeScript, Prisma, PostgreSQL, Next.js, and continuous integration. One example was learning about GitHub branches and the process of merging completed work into the main branch.

Some of my actual questions included:

> New branch or what?

> So merge it to main then what? Comment on the issue?

AI helped explain how branches, pull requests, issue tracking, and continuous integration work together. This was useful because I was learning these concepts while applying them to an actual project. However, AI sometimes assumed that I already understood certain concepts or provided instructions that did not match our project configuration. This required additional questions and clarification.

### 7. Answering a question in class or in Discord

I do not consider AI my primary source for answering questions in class or Discord. I prefer to answer based on my own understanding because I should be able to explain and defend the answer I provide.

If I am unfamiliar with a topic, a useful prompt would be:

> Explain why this GitHub Actions check failed in simple terms.

This approach allows me to understand the problem rather than simply posting an AI-generated response. The disadvantage of relying on AI for discussions is that it may provide incorrect information that I could unintentionally share with other students. Human communication also provides project-specific context that AI may not have.

### 8. Asking or answering a smart-question

One important concept I learned in ICS 314 was how to ask smart questions. Interestingly, this concept also applies to communicating with AI. There is a significant difference between asking:

> Why doesn't my code work?

And asking:

> Why does this function return undefined when I expect it to return a number?

The second question provides a more specific problem. When working on Manoa Carpool, I frequently provided AI with error messages, existing code, screenshots, and descriptions of expected behavior.

I learned that the quality of an AI response often depends on the quality of the question. Providing useful context generally reduces unnecessary responses. However, even a well-written question does not guarantee a correct answer.

### 9. Coding example e.g. “give an example of using Underscore .pluck”

AI is useful for generating small coding examples, especially when learning unfamiliar programming concepts. A representative prompt would be:

> Give me an example of a TypeScript class that stores products and checks whether enough inventory is available.

Small examples are helpful because they allow me to focus on a particular concept without dealing with an entire application. However, AI-generated examples are sometimes too simple compared to actual assignments. Understanding an example does not automatically mean that I can implement the same concept in a larger project.

### 10. Explaining code

I frequently use AI to explain code that I do not fully understand. This became particularly useful during the final project because multiple team members were working on the same application. I sometimes needed to understand how another person's implementation connected to my own work.

One of my questions regarding another GitHub issue was:

> I know this is not my issue, but does this connect to the ride detail page?

AI helped me understand possible connections between different components and features. The benefit is that I can ask follow-up questions without feeling pressured to understand everything immediately. The disadvantage is that AI can misunderstand the purpose of a function or component when it does not have enough information about the rest of the application.

### 11. Writing code

Writing code is one of the areas where I apply my 70/30 philosophy the most. I prefer to decide what a feature should accomplish before asking AI to implement or improve it. I provide requirements, existing code, and expected behavior.

For example, while developing the Manoa Carpool ride detail page, I decided that the interactive map should appear above the ride information. I used AI to help implement and refine the page using Next.js, React Bootstrap, and Leaflet.

After receiving the implementation, I still needed to run the application, inspect the interface, and determine whether the result matched my expectations. AI is useful for reducing repetitive coding work and helping me get started with unfamiliar libraries. However, it can also generate unnecessary code, introduce bugs, or make changes that I did not request.

Generating code is easy. Making sure that the generated code works correctly is a different responsibility.

### 12. Documenting code

I use AI to help organize technical documentation, GitHub issues, and project decisions. During the final project, our team discussed several features and rules, including cancellation penalties, user reports, driver information, and administrative actions.

I provided AI with our decisions and asked it to organize them into a readable Markdown document. One of my actual prompts was:

> Now make it into a proper md, the whole thing.

This helped turn scattered discussions into organized documentation that could be shared with team members. AI can organize large amounts of information quickly. However, it can also accidentally change the meaning of a requirement or present an undecided feature as a confirmed decision. For this reason, I still need to review the documentation before sharing it.

### 13. Quality assurance (QA)

Quality assurance was one of the areas where I experienced both the benefits and weaknesses of AI. A memorable example was a unit testing homework assignment. AI did not get the solution right on its first attempt, and multiple prompts and repeated testing were necessary.

A representative prompt was:

> Fix this function so that it passes the failing unit tests without breaking the tests that already pass.

This assignment demonstrated that AI can fix one problem while introducing another. Passing some unit tests does not mean that the implementation is complete.

Most of the time, we humans are still the ones doing quality assurance, even when AI writes the code. I experience this regularly in my personal game development project, Donaru Realm. AI can generate a feature or suggest a fix, but I am the one who runs the game, tests the feature, checks whether it behaves as intended, and reports any new bugs. Sometimes I spend more time testing and correcting the generated code than it took AI to write it.

This is one of the reasons I believe humans remain important in software engineering. AI can assist with quality assurance, but it cannot replace human judgment or proper testing. A working build does not necessarily mean that a feature works the way the developer intended.

### 14. Other uses in ICS 314 not listed

Another important use of AI was project management. During the final project, I used AI to help organize GitHub issues, identify dependencies, prioritize tasks, and understand effort tracking.

For example, I asked:

> What issue can I do? Prioritize issues with all dependencies closed. If not, we can just do one that doesn't require a lot of stuff.

This helped me think about which tasks could be completed without waiting for other team members. I also used AI to understand the difference between estimated effort, coding effort, and non-coding effort.

These experiences showed me that software engineering involves more than programming. Planning, communication, documentation, testing, and coordination are equally important. However, AI cannot accurately determine how much time I actually spent working. Effort tracking must still be based on honest records rather than AI-generated estimates presented as actual results.

## III. Impact on Learning and Understanding

AI has significantly influenced my learning experience in ICS 314. It has made unfamiliar concepts more approachable and allowed me to experiment with technologies that I previously had little experience using.

One of its greatest advantages is that I can ask questions at any time. When I encounter a problem outside class hours, I can receive an explanation without waiting until the next class. However, AI can also create a false sense of understanding. Just because I can generate a working application does not mean that I understand every part of it.

This is why I prefer to develop my own ideas first, attempt an implementation, and then consult AI. I also learned that debugging AI-generated code is a skill of its own. I need to understand error messages, inspect the implementation, perform tests, and determine whether the proposed solution is appropriate.

Some of my most valuable learning experiences came from situations where AI was wrong. These situations forced me to investigate the problem rather than simply accept the answer.

ICS 314 also helped me realize that I genuinely enjoy software development. Even when AI assists me, the process of designing a feature, implementing it, testing it, and seeing it work is something I find rewarding.

## IV. Practical Applications

Outside ICS 314, I use AI extensively in my personal software development project called Donaru Realm. It is a simulation game that I am developing using the Godot game engine and GDScript. The project includes interconnected systems such as character relationships, inventory management, economics, artificial intelligence for non-player characters, and medical simulation.

Similar to my approach in ICS 314, I usually develop the ideas and requirements myself before consulting AI. For example, I wanted to improve the game's equipment interface by allowing characters to equip and remove items without constantly closing the interface. I provided AI with the existing implementation, explained the expected behavior, and tested the proposed changes.

Even after receiving a solution, additional problems appeared, such as missing inventory actions and interface behavior that did not match my requirements. Most of the quality assurance was still my responsibility. This experience is similar to what I encountered in ICS 314. Software development is rarely completed with a single prompt. It requires repeated testing, debugging, and improvement.

I have also applied software engineering practices from ICS 314 to my personal project, including GitHub issues, milestones, branches, documentation, and feature planning. AI has helped me develop a project that would otherwise require significantly more time. However, the ideas, design decisions, and overall direction of the project remain my responsibility.

## V. Challenges and Opportunities

The biggest challenge I encountered when using AI was its reliability. AI can generate an answer that appears correct and confident even when it is wrong. It can also misunderstand requirements, use outdated information, or introduce new problems while attempting to fix existing ones.

Another challenge is the amount of context required. When working on a large application, providing only one function or file may not be enough for AI to understand the entire problem. There is also the risk of becoming too dependent on AI. If students immediately ask AI to complete every assignment, they may struggle when they need to solve problems independently.

Despite these challenges, I believe AI presents several opportunities for software engineering education. Instructors could provide exercises where students are required to review AI-generated code, identify its mistakes, and improve it. This would teach students how to evaluate AI rather than simply use it.

Students could also compare their own implementations with AI-generated solutions and discuss the advantages and disadvantages of each approach. Instead of treating AI as an automatic source of correct answers, courses could teach students how to work with an imperfect development assistant.

<p align="center">
  <img src="{{ site.baseurl }}/img/kanade_slams_sofa.gif" width="400" style="max-width: 100%; height: auto;" alt="Kanade slamming a sofa">
  <br>
  <em>When Chappy (ChatGPT) still hasn't fixed my code after the 53rd prompt.</em>
</p>

## VI. Comparative Analysis

Traditional teaching and AI-enhanced learning serve different purposes. Based on my experience, neither is a complete replacement for the other.

| Aspect | Traditional learning | AI-enhanced learning |
| --- | --- | --- |
| Engagement | Structured exercises and interaction with classmates | Immediate feedback and follow-up questions |
| Knowledge retention | Repeated practice builds memory and independence | Useful explanations, but easy to rely on too much |
| Practical skills | Builds fundamentals through independent work | Helps explore unfamiliar tools and larger projects |
| Debugging | Develops patience and systematic problem-solving | Suggests possible causes quickly, but can be wrong |

During a timed programming quiz, remembering a solution from previous practice can be faster than asking AI to generate one. On the other hand, when investigating an unfamiliar deployment error, AI can help narrow down possible causes.

I believe the most effective approach combines both methods. Students should develop their fundamental skills through traditional learning and use AI to support those skills rather than replace them.

## VII. Future Considerations

I believe AI will become increasingly important in software engineering education and professional software development. Future AI tools may become better at understanding entire codebases, identifying dependencies, generating tests, and maintaining documentation. This could reduce the amount of repetitive work developers need to perform.

However, I do not believe this will eliminate the need for human software engineers. Software engineering involves understanding what people need, making design decisions, evaluating trade-offs, communicating with team members, and taking responsibility for the final product.

AI may change how developers perform their work, but humans must still determine what should be developed and whether the result is acceptable. Future software engineering courses should teach students how to use AI responsibly. This includes prompt writing, code verification, security awareness, testing, and understanding the limitations of generated solutions.

Students should not only learn how to generate code with AI. They should also learn how to recognize when AI is wrong.

## VIII. Conclusion

My experience in ICS 314 has changed how I view both artificial intelligence and software engineering. AI has helped me learn unfamiliar technologies, develop applications, investigate errors, organize documentation, and manage projects. At the same time, it has introduced mistakes that required additional effort to resolve.

My 70/30 philosophy reflects how I want to continue using AI. I want the majority of the ideas, creativity, and decisions to come from me, while AI assists with implementation, brainstorming, and problem-solving.

I do not consider using AI a replacement for learning. Instead, I consider it another tool in a software engineer's toolbox, alongside Git, development environments, testing frameworks, and documentation.

ICS 314 has also helped me discover that software development is something I genuinely enjoy and could see myself pursuing as a career.

Ultimately, I believe that the future of software engineering should not be about humans competing against AI. It should be about humans learning how to use AI effectively while maintaining their creativity, independence, and responsibility.

**AI is a tool to use, not to abuse. We should control the tool, not allow the tool to control us.**

<p align="center">
  <img src="/img/kanade_slams_sofa.gif" width="400" alt="Kanade slamming a sofa">
  <br>
  <em>When Chappy (ChatGPT) still hasn't fixed my code after the 53rd prompt.</em>
</p>
