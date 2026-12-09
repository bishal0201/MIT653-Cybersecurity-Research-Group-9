# When do AI coding assistants help students learn to program?

MIT653 Research Methods · Week 4 · Trimester 3, 2026  
Worked example for group discussion

**Research question.** In early programming education, how do AI-generated solutions, hints and interactive exercises affect what students can complete with assistance and what they can do independently afterwards?

## Introduction

A student can submit a working program after accepting a suggestion, yet struggle to change one condition in that program. A second student can spend longer on the first task because a hint asks them to reason through the error, then recognise the error on the next task. These two situations call for different measures of success. This review examines ten empirical papers on code generation, debugging and programming practice. The settings range from a youth Python course to early undergraduate courses, including one second-year systems course. [1] [2] [6] [8]

## Purpose and aims of the literature review

The purpose is to identify which claims about learning the evidence supports. The review asks three questions.

1. What do students gain on the task where the assistant is available?
2. Which studies check whether students can write, modify or debug code after assistance is removed?
3. What decisions does each tool leave to the student, and how might those decisions help explain differences across studies?

## Literature review process

### Task 1 · Search keywords

| Concept | Search terms |
| --- | --- |
| Learners and setting | novice programmer, introductory programming, CS1, CS2, first-year computing, programming education |
| Type of assistance | AI code generator, generative AI, large language model, LLM, Copilot, Codex, AI tutor |
| Learning activity | code writing, code modification, debugging, compiler error, hint, Parsons puzzle, prompt problem |
| Outcome | task completion, code correctness, learning, retention, transfer, engagement, help seeking |

A broad query for the group's database search is given below. Start with the first two lines. Add the third to narrow the results to particular tasks or outcomes.

```text
("introductory programming" OR "novice programmers" OR CS1 OR CS2)
AND ("AI code generator" OR "large language model" OR Copilot OR Codex OR "generative AI")
AND (debugging OR hints OR "code modification" OR learning OR retention OR transfer)
```

### Task 2 · Sources, databases and selection criteria

| Source | Role in this review |
| --- | --- |
| ACM Digital Library | Publication database for the ten included journal and conference articles. Search by concept or exact title. The references link to the published records by DOI. |
| arXiv | Open research repository used for discovery and to consult authors' versions. Each reference also links to the corresponding open record. |
| Secondary and tertiary sources | Reviews and textbooks can supply background vocabulary. The ten places in the evidence set are reserved for papers reporting observations of learners. |

**Include** English-language empirical journal or conference papers published from 2023 through 9 December 2026 that study school-age novices or early undergraduate programming students, involve an LLM-based programming tool and report learner behaviour, experience or performance. One second-year course is included to examine whether guided help works at classroom scale [6].

**Exclude** professional-developer-only studies, model benchmarks without learners, design proposals without a learner evaluation, and duplicate versions of an included paper. A second paper on the same dataset is eligible when it answers a different question. Flag that relationship when weighing the evidence [1] [2].

**How the ten were found.** This worked example used searches of indexed arXiv material, followed by exact-title and DOI lookups and checks against authors' papers. Searches included the phrases below. Each article was screened for its population, tool and outcome. Titles and DOIs identified duplicate versions. The ten articles were selected to cover different forms of help and study designs. This is a focused narrative review. No comprehensive screening total was recorded.

| Search trail | What it added to the selection |
| --- | --- |
| Novice programming, AI code generators, Codex, Copilot and self-paced learning | An experiment, its follow-up analysis of learner strategies, and a classroom-assignment observation [1] [2] [3] |
| Prompt problems, natural language prompting and manual code editing | Studies of how learners specify a solution and revise generated code [4] [10] |
| CodeTailor, CodeAid and CodeHelp in programming education | Three designs that ask the learner to complete some part of the solution [5] [6] [7] |
| GPT hints for compiler errors and CodeTutor in introductory computer science | Two comparisons with later performance measures [8] [9] |

For each article, the extraction below records the method, finding, limitation and contribution to the question. The concept matrix codes each paper by what it examined. The synthesis gives more weight to unaided attempts when drawing conclusions about independent skill.

## Task 3 · Evidence from ten articles

| Paper | Method and setting | Main finding | What it tells us about the question, and its limit |
| --- | --- | --- | --- |
| [1] Kazemitabaar, Chow et al. | Controlled study of 69 learners aged 10–17. Students practised Python with or without access to Codex, then modified code manually and took a delayed test. | With Codex, students completed 1.15 times as many authoring tasks and earned 1.8 times the authoring score. The groups did not differ significantly overall on the one-week retention test. | The strongest improvement was on the assisted task. The delayed result leaves uncertainty about the size and direction of any lasting benefit. |
| [2] Kazemitabaar, Hou et al. | Thematic analysis of the logs of 33 Codex users from [1]. The authors compared whole-task prompts, stepwise prompts, hybrid work and manual coding. | Whole-task prompting had the highest authoring correctness and the lowest correctness on the subsequent modification task during practice. | The way students use the same tool may matter. Students chose their strategies, and the sample overlaps with [1], so this adds an explanation rather than an independent replication. |
| [3] Prather et al. | Researchers observed introductory students using Copilot on an assignment and interviewed them about the experience. | Some students tried to steer the next suggestion. Others spent time interpreting unsuitable completions and followed them away from their intended solution. | Observations expose a cost that a passing submission can hide. Students must judge when to reject a suggestion. One assignment cannot establish a lasting effect on learning. |
| [4] Denny et al. | Students in CS1 and CS2 wrote prompts in Promptly. The tool ran the generated programs against tests. The authors examined interactions and student reflections. | Students valued having to express the program's behaviour precisely and encountering programming constructs through generated examples. | Test cases give students feedback on their specification. Positive reflections do not establish gains in unaided code writing. |
| [5] Hou et al. | Within-participant study of 18 novices. Each tried personalised puzzles that required ordering blocks of code, and direct AI solutions. An unaided post-test followed. | Students reported greater engagement with puzzles and independently reused more of the elements practised with puzzle support on related post-test tasks. | Reconstructing a solution gave learners practice they could use on a closely related problem. The small sample and immediate test leave longer-term transfer open. |
| [6] Kazemitabaar, Ye et al. | Twelve-week CodeAid deployment in a second-year C programming course of about 700 students. Evidence included about 8,000 uses, surveys and student and educator interviews. | Pseudocode and annotations offered ways to proceed while leaving implementation to the student. The researchers also identified a need for users to inspect and steer responses. | The study shows how guided assistance can operate in a large course. Course enrolment is distinct from actual tool use, and the deployment does not isolate an effect on unaided grades. |
| [7] Liffiton et al. | Twelve-week deployment of CodeHelp in a first-year course with 52 students. The researchers examined interaction records and user feedback. | Students valued getting help when needed, especially with error messages. The instructor described how it complemented existing support. | Availability helps explain why students consult a tool while stuck. Perceived usefulness alone cannot establish later debugging ability. |
| [8] Pankiewicz and Baker | A university course compared ordinary compiler feedback with GPT-4 hints available during the first half of each module. Hints were then withdrawn. | Results during hint access varied by error type. After withdrawal, the previously assisted group performed better on five of the six common error types examined. | Withdrawing hints creates a direct check on subsequent debugging. The result concerns the selected compiler errors and leaves wider transfer uncertain. |
| [9] Lyu et al. | Semester-long comparison of 50 introductory students with and without access to CodeTutor. The authors used a pre-test, course scores, a final exam and student feedback. | The CodeTutor group showed a larger gain from pre-test to final course score. Students also expressed increasing preference for help from human teaching assistants. | This adds a longer classroom perspective. The final course score combines labs, assignments and exams, so it answers a broader question than a stand-alone unaided test. |
| [10] Pădurean et al. | Researchers analysed 13,305 interactions from 355 introductory students during a three-day lab that allowed both prompting and manual code edits. | Students often prompted for a first version, then made small edits after a failed run. Manual edits became more frequent as tasks became harder. | The logs show students using generated code as a starting point and applying local repairs. The observed sequence cannot establish which action caused learning. |

### Common themes and differences

**Finishing a task and retaining a skill require different tests.** The Codex experiment produced a large advantage on authoring scores but an inconclusive overall difference one week later [1]. Its follow-up analysis helps explain why a class average can conceal different experiences. Within the assisted group, the students' strongest strategy for getting the first answer was associated with their weakest performance on the next modification [2]. The two papers draw on the same experiment, so they provide two views of that evidence.

**The part left to the learner matters.** In Promptly the student specifies the behaviour, in CodeTailor the student assembles the solution, and with compiler hints the student still has to diagnose and repair the code [4] [5] [8]. Of these three, the latter two directly observed performance after help ended. Copilot observations and editing logs add another distinction. Reading a suggestion can divert attention, while making a targeted edit after a failed test can keep the learner involved in diagnosis [3] [10].

**Classroom usefulness and learning outcomes answer different questions.** The CodeHelp and CodeAid deployments show why students seek help and how educators can support a large class [6] [7]. CodeTutor adds a semester-long comparison with a course outcome [9]. Taken together, the studies support a claim about access to feedback and provide some evidence on achievement. Their different tasks, measures and student populations prevent a single estimate of learning gain.

### Research gaps and unresolved issues

- **Retention over time.** The puzzle study tested related problems soon after practice [5], and the Codex study included a one-week test [1]. A multi-week follow-up on a new problem could distinguish remembering a practiced procedure from choosing it independently.
- **Who benefits from each form of help?** Students chose their prompting approach in [2]. Students in [10] also differed in prior performance and how they edited. Assigning different forms of help within prior-skill groups would help distinguish an effect of the tool from a difference already present between learners.
- **Which form of help fits which task?** An error-specific hint, a puzzle and a complete solution were evaluated in different settings [1] [5] [8]. Comparing them on the same task with a common unaided follow-up would give teachers a firmer basis for choosing among them.

## Task 4 · Proposed report outline

| Order | Section | What the section will establish |
| --- | --- | --- |
| 1 | Introduction, scope and aims | Define assisted completion and independent learning, then state the research question. |
| 2 | Review process | Explain the search terms, publication sources, selection rules and overlapping dataset. |
| 3 | Full-code assistance | Compare completion and modification scores, using observations to explain how students handle suggestions [1] [2] [3]. |
| 4 | Guided practice | Compare specifying, assembling and repairing programs. Identify where an unaided test follows practice [4] [5] [8]. |
| 5 | Classroom use | Examine help seeking, course grades and editing behaviour in real courses [6] [7] [9] [10]. |
| 6 | Discussion and conclusion | Weigh independent assessments against perception and usage evidence. State where longer follow-up is needed. |
| 7 | References | List the ten published articles and a route to each open paper. |

## Task 5 · Concept matrix

The cells name the evidence for each theme. A dash means the theme was outside the focus of this extraction. The introduction, aims, process, map and references in this file complete the other report sections for Task 5.

| Paper | Work with AI available | Student decisions and strategies | Later or unaided performance | Classroom use and experience |
| --- | --- | --- | --- | --- |
| [1] Codex experiment | Completion and authoring scores | — | Manual changes and one-week test | — |
| [2] Codex strategies | Correctness by approach | Whole-task, stepwise, hybrid or manual | Subsequent manual modification | — |
| [3] Copilot observations | Suggestions during an assignment | Steer, inspect or follow a suggestion | — | Student interviews |
| [4] Prompt Problems | Tests of prompt-generated programs | Specify behaviour and revise prompts | — | CS1 and CS2 reflections |
| [5] CodeTailor | Puzzle and direct-solution practice | Reconstruct a solution from blocks | Reuse on an unaided post-test | Engagement ratings |
| [6] CodeAid | Pseudocode and annotated fixes | Interpret and steer guidance | — | Term-long logs and interviews |
| [7] CodeHelp | Error explanations on demand | Formulate a help request | — | Term-long usage and feedback |
| [8] Compiler hints | Responses to six common error types | Diagnose and retry | Performance after hints ended | Focus and frustration surveys |
| [9] CodeTutor | Tutor-supported coursework | Prompt formulation | Final exam without CodeTutor | Semester grades and feedback |
| [10] Prompting and editing | Logged runs and revisions | Switch from prompts to manual edits | Unaided test scores used to group learners | Three-day course lab |

### Literature map

The numbers in the diagram refer to the papers listed below. Each path connects a form of assistance to an outcome the studies actually examined.

```mermaid
flowchart TD
    A["AI assistance in early programming courses"]
    B["Generate or edit code · 1, 2, 3, 10"]
    C["Guide practice with tests, puzzles or hints · 4, 5, 8"]
    D["Offer help across a course · 6, 7, 9"]
    E["Task completion and student choices · 1, 2, 3, 4, 10"]
    F["Performance after help ends · 1, 2, 5, 8, 9"]
    G["Help seeking and student experience · 4, 5, 6, 7, 8, 9"]
    A --> B
    A --> C
    A --> D
    B --> E
    B --> F
    C --> E
    C --> F
    C --> G
    D --> F
    D --> G
```

**Answer to the research question.** Full-code generation can improve immediate task completion [1]. The clearest evidence for later independent performance comes from tasks that gave students work to do during practice and then removed the help, such as reconstructing code or fixing a compiler error [5] [8]. A short, closely related post-test supports a narrower conclusion than success on a new task weeks later. Evidence for that longer-term outcome remains limited in these ten papers.

### References

Reference numbers are used throughout the review and map. The DOI identifies the published paper. The open copy provides an alternative reading route.

1. Kazemitabaar, M., Chow, J., Ma, C. K. T., Ericson, B. J., Weintrop, D., & Grossman, T. (2023). Studying the effect of AI Code Generators on Supporting Novice Learners in Introductory Programming. *CHI Conference on Human Factors in Computing Systems*. [DOI][1] · [Open copy](https://arxiv.org/abs/2302.07427)
2. Kazemitabaar, M., Hou, X., Henley, A. Z., Ericson, B. J., Weintrop, D., & Grossman, T. (2023). How Novices Use LLM-Based Code Generators to Solve CS1 Coding Tasks in a Self-Paced Learning Environment. *Koli Calling International Conference on Computing Education Research*. [DOI][2] · [Open copy](https://arxiv.org/abs/2309.14049)
3. Prather, J., Reeves, B. N., Denny, P., Becker, B. A., Leinonen, J., Luxton-Reilly, A., Powell, G., Finnie-Ansley, J., & Santos, E. A. (2023). “It’s Weird That it Knows What I Want”: Usability and Interactions with Copilot for Novice Programmers. *ACM Transactions on Computer-Human Interaction, 31*(1), Article 4. [DOI][3] · [Open copy](https://arxiv.org/abs/2304.02491)
4. Denny, P., Leinonen, J., Prather, J., Luxton-Reilly, A., Amarouche, T., Becker, B. A., & Reeves, B. N. (2024). Prompt Problems: A New Programming Exercise for the Generative AI Era. *ACM Technical Symposium on Computer Science Education*. [DOI][4] · [Open copy](https://arxiv.org/abs/2311.05943)
5. Hou, X., Wu, Z., Wang, X., & Ericson, B. J. (2024). CodeTailor: LLM-Powered Personalized Parsons Puzzles for Engaging Support While Learning Programming. *ACM Conference on Learning @ Scale*. [DOI][5] · [Open copy](https://arxiv.org/abs/2401.12125)
6. Kazemitabaar, M., Ye, R., Wang, X., Henley, A. Z., Denny, P., Craig, M., & Grossman, T. (2024). CodeAid: Evaluating a Classroom Deployment of an LLM-based Programming Assistant that Balances Student and Educator Needs. *CHI Conference on Human Factors in Computing Systems*. [DOI][6] · [Open copy](https://arxiv.org/abs/2401.11314)
7. Liffiton, M. H., Sheese, B. E., Savelka, J., & Denny, P. (2023). CodeHelp: Using Large Language Models with Guardrails for Scalable Support in Programming Classes. *Koli Calling International Conference on Computing Education Research*. [DOI][7] · [Open copy](https://arxiv.org/abs/2308.06921)
8. Pankiewicz, M., & Baker, R. S. (2024). Navigating Compiler Errors with AI Assistance: A Study of GPT Hints in an Introductory Programming Course. *ACM Conference on Innovation and Technology in Computer Science Education*. [DOI][8] · [Open copy](https://arxiv.org/abs/2403.12737)
9. Lyu, W., Wang, Y., Chung, T. (R.), Sun, Y., & Zhang, Y. (2024). Evaluating the Effectiveness of LLMs in Introductory Computer Science Education: A Semester-Long Field Study. *ACM Conference on Learning @ Scale*. [DOI][9] · [Open copy](https://arxiv.org/abs/2404.13414)
10. Pădurean, V.-A., Gotovos, A., Ghosh, A., Denny, P., Leinonen, J., Luxton-Reilly, A., Prather, J., & Singla, A. (2026). Interleaving Natural Language Prompting with Code Editing for Solving Programming Tasks with Generative AI Models. *ACM Conference on Innovation and Technology in Computer Science Education*. [DOI][10] · [Open copy](https://arxiv.org/abs/2509.14088)

[1]: https://doi.org/10.1145/3544548.3580919
[2]: https://doi.org/10.1145/3631802.3631806
[3]: https://doi.org/10.1145/3617367
[4]: https://doi.org/10.1145/3626252.3630909
[5]: https://doi.org/10.1145/3657604.3662032
[6]: https://doi.org/10.1145/3613904.3642773
[7]: https://doi.org/10.1145/3631802.3631830
[8]: https://doi.org/10.1145/3649217.3653608
[9]: https://doi.org/10.1145/3657604.3662036
[10]: https://doi.org/10.1145/3803400.3809312
