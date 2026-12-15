# R&D SE2 Performance Guidelines

Source: MongoDB R&D SE2 Performance Guidelines (Software Engineer 2 / L6).

For context on goals, principles, and how Success Indicators (SI2, SI3, SI4) are evaluated, see the Introduction to Engineering Title Performance Guidelines and [Software Engineer Title Matrix](software-engineer-title-matrix.md).

## Baseline Expectations for an SE2 (SI2)

This section describes the baseline expectations for a Software Engineer 2 (SE2), consistent with SI2 ("Meets Expectations"):

> You contribute to the team's goals and the team is able to achieve more because you're a part of it. You act in accordance with MongoDB's core values and leadership principles. You're learning and growing as you actively work towards an SE3 role. You're completing work with increasing autonomy and less direct guidance.

Lists are numbered to ease referencing and are not exhaustive or priority ordered.

### Technical Impact

1. I generally write clear code with appropriate test coverage.
   - My code demonstrates familiarity with basic features of the language(s) I work in.
   - I write effective tests for common use cases. I may not recognize edge cases that need testing or know how to write tests for complex scenarios without guidance.
   - I write legible code. My PRs may have room for improvement on code readability, but others can usually follow what my code does.
   - My code demonstrates attempts at writing reusable and maintainable code and I often succeed at it, for example by eliminating the need for duplicating code.
   - With larger scopes of work (e.g., more complex problems, more code involved), my code may become less reusable, easy-to-follow, maintainable, and well-tested.
2. I proactively identify areas of the software development lifecycle (SDLC) relevant to my team that I do not fully understand and work with my lead / team to understand them better.
   - SDLC refers to the process of work being proposed, designed, implemented, released, and maintained.
3. I stay aligned with my manager about the appropriate balance of quality and velocity for all tasks I undertake.
4. I am able to work productively and mostly independently in areas of the codebase that I already have experience with.
5. Given an introduction to a well-defined small task, I independently drive the task to completion. When working on a challenging task that is new to me, I may require hands-on guidance from another engineer, but I am able to make progress independently based on their direction.
6. I demonstrate ownership by:
   - Participating in technical discussions pertaining to the features I work on.
   - Ensuring that code I put up for review achieves the goals described in the linked ticket.
   - Taking initiative to help investigate any reported bugs in my work.
7. I effectively apply my team's development process best practices to ensure the pull request is ready for review before asking others to provide feedback.
   - I respond to code review comments quickly and effectively.
   - My PRs may sometimes require multiple rounds of review and require significant changes.
8. When requested as a reviewer on a PR or functional specification I engage in thoughtful conversations in order to understand the proposed changes. I may not be the final approver, but I try to provide actionable feedback.
9. When I am blocked I communicate this to the team.
   - I may sometimes spend too much or too little time trying to unblock myself before reaching out. I consult with my manager to determine how much time to take to unblock myself before asking for help.
   - When I do reach out, I include sufficient context about the approaches I have already tried. I am building knowledge of the most effective channels that can be used to get help outside my immediate team.
10. I understand the goals of my team and how my work aligns with those goals. I ask questions to better understand the details of my team's business goals and technical direction.
11. I understand what components exist in the systems my team works on, and I have a general understanding of how these components fit together. My code, approach to tickets, and technical communication reflect this understanding.
12. I have a growth mindset and apply previous feedback to new situations, tasks, and parts of the codebase.

### Team Impact

1. I help interns and new grads onboard to the team as opportunity allows. I help other teammates with areas I am familiar with when asked.
2. I contribute positively to a solution-focused, collaborative, and healthy team culture.
3. When serving on an interview panel, I submit timely and detailed feedback, and actively participate in roundtable discussions.
4. I express disagreements constructively and earnestly consider differing points of view.
5. I commit to decisions made after discussion even if I don't agree.
6. I demonstrate emotional regulation. For example, I respectfully listen to and engage with constructive feedback.

### Product Improvement

1. I am familiar with the basics of how a user interacts with my product and bring that understanding to the tasks I work on. I may not understand all criteria by which users evaluate my product, but I am working to improve my understanding of the user perspective. This could include asking questions, consuming customer-facing enablement content, and using the product myself.
2. I independently file tickets for bugs that I find in my product.

### Process Fidelity and Improvement

1. I follow my team's day-to-day processes (e.g., related to code review and everyday tickets).
2. I am learning about inter-team and less frequently used team processes (e.g., related to project scoping or completion) and am able to apply them where applicable with guidance.
3. I speak up if I find a process confusing or difficult to follow.
4. I provide clear updates on ticket progress when prompted.

### Product Support

1. I am effective at diagnosing problems and identifying root causes in parts of the system I have experience with.
   - I am familiar with basic features of tools used to investigate customer issues. I may not know more complex features of these tools that would help me to investigate issues more efficiently, and I may not always select the best tool for an investigation.
2. I take opportunities to investigate issues outside my area of expertise in order to expand my knowledge. I ask for help when needed.
3. I am learning how to handle customer escalations effectively. I ask questions and relay findings to stakeholders (like TSEs). I may sometimes include too much or too little technical detail. I may not always correctly assess the severity of a customer issue, but consult my team for guidance when necessary.

### Technical Communication

1. I make constructive comments on documents, tickets, pull requests, and in technical conversations. My comments may sometimes lack depth or clarity, but I am able to explain my reasoning when prompted.
2. Most of my communication on Slack is easy to understand, responsive, and sufficiently targeted (e.g., in the appropriate channel, judicious use of @mentions). I may still be working on improving its clarity and making it easier to follow in all cases.
3. If I don't know the best medium or audience for a given topic or discussion, I consult my team lead or others on the team. Over time I require less input on how to initiate communication.
4. I am learning to communicate precisely, accurately, and at the right level of detail, and succeed in doing so when communicating about familiar topics.

## Examples for SI3+

This section provides examples of ways that SE2s might exceed expectations and effect the impact required for SI3 or SI4:

> You are doing an excellent job, exceeding the expectations of the SE2 role in ways that have a significant positive impact on the team, product, customers, and/or company. You may be meeting some of the expectations for the SE3 role. You are a role model for other SE2 engineers and you demonstrate MongoDB's core values and leadership principles in action.

See also the [R&D SE3 Performance Guidelines](se3-performance-guidelines.md), since behaviors that meet or exceed SE3 expectations also exceed SE2 expectations.

### Technical Impact

1. I achieve better outcomes through asking pointed questions and considering unknowns in my work (e.g., considering callers and API guarantees before changing interfaces).
2. My PRs show consideration to more than just achieving the task described in the ticket on the happy path. They also consider secondary effects like error handling, logging, observability, documentation, and how the code might interact with existing systems.
3. I can drive to completion ambiguous tasks where it isn't clear based on the ticket exactly what change needs to be made. I involve other members of the team, as appropriate, but drive the process independently.
4. My technical expertise is especially deep or broad. For example, my team depends on my knowledge of a particular system, or I am able to work with independence across many parts of my team's codebase.
5. I am able to effectively plan and implement projects of small-to-medium complexity.

### Team Impact

1. I give informative presentations on technical topics of interest to my team that fall within my scope of knowledge.

### Product Improvement

1. I proactively drive high-impact areas of improvement (e.g., reducing flaky tests) for the team on a regular basis. I don't just complete my assigned work but think more broadly about the team and product and suggest improvements.

### Product Support

1. I independently own communication and investigation of customer escalations.

### Technical Communication

1. I ask insightful questions after doing the appropriate (which also means not too much) amount of research on my own first.
2. I raise important discussion topics that help drive meaningful change.
