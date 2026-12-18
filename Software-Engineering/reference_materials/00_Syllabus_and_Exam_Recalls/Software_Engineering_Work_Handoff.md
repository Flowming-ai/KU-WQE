# Software Engineering Exam — Work Mode Handoff

> Purpose: Transfer the context of an ongoing Software Engineering exam reconstruction and revision project into ChatGPT Work. This document distinguishes **user-confirmed observations**, **assistant hypotheses**, and **unknowns**. Do not treat reconstructed example questions as the original exam.
>
> Language preference: Explain in Chinese, but retain professional terms, question stems, model answers, and technical terminology in **English**. Keep responses direct and substantive. The user wants exam-focused materials, not broad generic tutorials.

## 1. Project background and goal

The user has partially seen a Software Engineering exam paper and is reconstructing its tested topics and question formats from memory. They want a complete, exam-oriented revision plan and potentially mock exams. The exam is reportedly **one large Scenario followed by multiple related questions**, rather than independent abstract questions. The user says the relevant teaching scope starts around the midterm and extends **through Software Testing**. It is not yet clear whether Testing is literally the last chapter, or whether Maintenance, DevOps, MLOps, etc. follow it.

Primary tasks for Work:
1. Preserve the confirmed topic/question-format inventory below.
2. If the user supplies lecture slides, syllabus, assignments, sample exams, or the original paper, use those as the highest-priority evidence to map the actual scope and fill gaps.
3. Build exam-style practice centered on a **single realistic, rich Scenario** with short answers, fill-in tables, four-option MCQs, classification, and justification questions.
4. Prepare concise, technically correct model answers and marking points in English, with Chinese explanations as needed.
5. Separate **confirmed exam evidence** from **predicted additional topics**. Avoid asserting that speculative examples are real exam questions.

## 2. Confirmed or user-reported inventory: 17 topics

The numbering below is stable and matches the previous conversation.

| # | Topic | User-reported question format | Specific details / confidence |
|---|---|---|---|
| 1 | **EARS — Easy Approach to Requirements Syntax** | **Short answer** | Given Scenario or statements, formulate well-structured requirements. User saw EARS. Exact original prompt unknown. |
| 2 | **Requirements Traceability** | **Short answer** | User confirmed an added/new requirement and how traceability helps. Likely Change Impact Analysis: affected Design, Implementation/Code, Test Cases. Appears immediately after EARS as the next subquestion. |
| 3 | **Functional Requirements (FR) / Non-Functional Requirements (NFR)** | **Fill columns/table** | A source passage contains **many Stakeholder Statements**; extract **4 FR and 4 NFR**. May need to choose relevant statements and rewrite them as requirements. |
| 4 | **Stakeholder Conflicts** | **Two-column fill-in table** | Exact column headings recalled: **“Statements that clash”** and **“Questions to ask (Who, What, How)”**. Identify clashing statements and formulate clarification questions addressed to the appropriate stakeholders. |
| 5 | **Stakeholders & Main Concerns** | **Fill columns/table** | Match Stakeholders to Main Concern, based on Scenario. |
| 6 | **Requirements Elicitation** | **Two-column fill-in table** | **“Technique”** and **“Why Useful”**. User confirmed earlier reconstruction of this type. Techniques might include Interviews, Questionnaires/Surveys, Observation, Workshops, Prototyping, Document Analysis, Brainstorming. Exact row count unknown. |
| 7 | **Characteristics of Good Requirements** | **Four-option MCQ** | Choose a characteristic among four terms. Examples: Correct, Complete, Consistent, Unambiguous, Feasible, Verifiable/Testable, Traceable, Necessary. |
| 8 | **INVEST Properties** | **Four-option MCQ** | Independent, Negotiable, Valuable, Estimable, Small, Testable (typically for Agile User Stories). |
| 9 | **High-Risk Project: Process Model Selection** | **Short answer** | Asked **which process model, what it does/how it works, and why**. Expected standard answer **Spiral Model** due to explicit Risk Analysis and iterative risk reduction. |
| 10 | **Waterfall / Agile / Spiral comparison** | **Low / Medium / High fill-in table** | Models are columns or comparison options. User recalls a row about **Time**, but not whether it means Development Time, Time to First Delivery, Time to Market, etc. Other possible criteria: Flexibility, Customer Involvement, Risk Management, Cost, Change Handling. **Do not invent an authoritative answer matrix** without seeing actual criterion labels or lecture slides. |
| 11 | **Actor / Secondary Actor** | **Short answer** | Explain or identify actors and their roles in a Use Case. Primary Actor achieves a goal; Secondary Actor provides supporting services. Exact question unknown. |
| 12 | **Use Case Identification** | **Judgment + short justification** | Decide whether a statement is a Use Case, explain why. Focus on Actor–System interaction and Actor Goal, not technical implementation or a mere quality constraint. |
| 13 | **UML Use Case relationships: «include» and «extend»** | **Fill columns/table AND an additional MCQ** | User originally thought “exclude,” then confirmed **extend**. Another MCQ asks which relationship statement is correct; correct answer involves «include» / «extend». Include = required reused behavior; Extend = conditional extension. Know arrow directions. |
| 14 | **Software Maintenance Types** | **Fill columns, selection-like** | Corrective, Adaptive, Perfective, Preventive; match Scenario examples to types. |
| 15 | **Various Ops** | **Several MCQs** | Exact names/topics unconfirmed. Plausible DevOps, DevSecOps, MLOps, GitOps, DataOps; don't assume all are on the syllabus. |
| 16 | **Vague Requirement → Verifiable Requirement** | **Short answer** | Rewrite an imprecise requirement to make it measurable/testable; define measurable threshold, condition, and expected behavior. |
| 17 | **Data Drift** | **MCQ** | User remembers that **Data Drift** is the correct choice but not the question stem. Distinguish input-distribution shift from Concept Drift and Model Degradation. Potentially part of MLOps. |

### Important formatting and question-count nuances

- #1, #2, #9, #11, #16: **short answer**.
- #3, #4, #5, #6, #10, #13: **fill-in tables/columns**.
- #7, #8: **four-choice MCQs**.
- #12: **judge and explain**.
- #14: **fill-in column with a choice/matching character**.
- #15: **multiple MCQs**.
- #17: **MCQ**.
- #13 has **both** a table-format question and a separate MCQ.
- #10 contains a **Time** dimension, but its meaning is unknown.
- The user confirmed #2 and #6 matched earlier assistant examples, not the precise verbatim wording of the exam.

## 3. High-yield content and draft model answers

### 3.1 EARS patterns

- **Ubiquitous:** `The system shall ...`
- **Event-driven:** `When <trigger>, the system shall <response>.`
- **State-driven:** `While <state>, the system shall <response>.`
- **Optional:** `Where <feature/condition>, the system shall <response>.`
- **Unwanted behaviour:** `If <undesired condition>, then the system shall <response>.`

Example: `When a user enters an incorrect password, the system shall display an error message.`

### 3.2 Traceability short-answer model

> Traceability helps identify affected design components, implementation modules, and test cases when a new requirement is added. It supports change impact analysis and ensures the requirement is correctly implemented and tested.

Keywords: Requirements Traceability Matrix (RTM), Forward/Backward/Bidirectional Traceability, Change Impact Analysis, Design, Implementation, Test Cases. Distinguish a genuinely new requirement from an existing one being modified if the question makes that distinction.

### 3.3 FR vs NFR

- FR: **What the system does**, e.g., allow users to register for courses, authenticate users, send notifications.
- NFR: **Quality attribute or constraint**, e.g., performance, security, availability, scalability.
- Avoid copying vague statements uncritically; write precise `The system shall ...` formulations.

### 3.4 Stakeholder clash question

Exact remembered table headings:

| Statements that clash | Questions to ask (Who, What, How) |
|---|---|
| Students want to register anytime; administrators require a registration deadline. | **Who:** Ask students and administrators. **What:** Are late registrations ever necessary? **How:** Could exceptions be processed with approval? |

The right-hand side asks for **questions**, not just a proposed solution. Clarification and negotiation are central.

### 3.5 Stakeholder / Main Concern examples

| Stakeholder | Typical main concern |
|---|---|
| End User | Usability, relevant functions |
| Customer / Sponsor | Business value, cost |
| Developer | Technical feasibility |
| Project Manager | Schedule, budget |
| System Administrator | Reliability, maintainability |
| Security Officer | Security, privacy |

These are examples; answer using the specific Scenario rather than a fixed mapping.

### 3.6 Elicitation Technique / Why Useful

| Technique | Why Useful |
|---|---|
| Interviews | Obtain detailed individual requirements and explanations. |
| Questionnaires / Surveys | Collect structured feedback from many users efficiently. |
| Observation | Discover real workflows and tacit needs. |
| Workshops | Align stakeholders and negotiate conflicting requirements. |
| Prototyping | Help stakeholders visualize the system and clarify ambiguous requirements. |
| Document Analysis | Discover existing rules, workflows, and constraints. |
| Brainstorming | Generate alternative ideas and candidate requirements. |

### 3.7 INVEST and Good Requirements

- INVEST = **Independent, Negotiable, Valuable, Estimable, Small, Testable**.
- Good Requirements = **Correct, Complete, Consistent, Unambiguous, Feasible, Verifiable/Testable, Traceable, Necessary**, depending on course definitions.
- Typical distinction: INVEST targets User Stories, while Good Requirements concerns general requirements quality.

### 3.8 High-risk project model

> I would choose the Spiral Model. It combines iterative development with systematic risk analysis. Each cycle includes planning, risk assessment, development, and evaluation. It is suitable for high-risk projects because risks are identified and mitigated early and repeatedly.

### 3.9 Waterfall / Agile / Spiral

- Waterfall: sequential phases; suited to stable requirements, less adaptable to change.
- Agile: iterative/incremental, frequent stakeholder feedback, adaptable to changing requirements.
- Spiral: iterative and explicitly risk-driven; strong risk analysis, often complex and costly.
- **Caution:** Low/Medium/High rankings for **Time**, **Cost**, **Documentation**, and even some other criteria vary by teaching material and definition. Request actual lecture comparison slide if possible.

### 3.10 Actor and Use Case

- **Actor**: external role or system interacting with the subject system.
- **Primary Actor**: initiates/uses system to achieve a goal.
- **Secondary Actor**: supports the system's realization of the goal (e.g., external payment service).
- A **Use Case** captures goal-oriented interaction; `Student registers for course` is a plausible Use Case; `System uses MySQL` is an implementation decision; `Response time under 2 seconds` is an NFR.
- **«include»**: base Use Case includes mandatory reused behavior; arrow from base to included Use Case.
- **«extend»**: extension is optional/conditional; arrow from extending Use Case to base Use Case.

### 3.11 Maintenance types

| Type | Recognition cue | Example |
|---|---|---|
| Corrective | Fix a defect | Fix a login bug |
| Adaptive | Adapt to external environment | Support a new OS or regulation |
| Perfective | Improve or enhance | Improve performance or usability |
| Preventive | Reduce future faults/maintenance risk | Refactor fragile code |

### 3.12 Ops and Data Drift

- DevOps = Development + Operations collaboration and delivery automation.
- DevSecOps = Security integrated into DevOps.
- MLOps = operational lifecycle of ML models.
- GitOps = Git as declarative source of truth for operations/deployment.
- DataOps = data pipeline/process reliability and collaboration.
- Data Drift = statistical distribution of model inputs changes over time.
- Concept Drift = relationship between input features and target changes over time.

These Ops are candidate study topics, not a verified exhaustive exam list.

### 3.13 Vague → Verifiable

| Vague | More verifiable (illustrative thresholds, not from source) |
|---|---|
| The system should be fast. | The system shall respond within 2 seconds for at least 95% of requests under normal load. |
| The system should be reliable. | The system shall achieve at least 99.9% monthly availability. |
| The system should be easy to use. | At least 90% of first-time users shall complete registration within 3 minutes without assistance in a usability test. |

Emphasize specific metrics, conditions, thresholds, and an objectively testable outcome. If the Scenario gives numbers, use those instead of inventing them.

## 4. Additional syllabus areas not yet observed in the paper (PREDICTIONS ONLY)

The user asked what may be missing, given the scope up to Testing. The following were suggested as **possible additional study areas**, not confirmed questions:

1. **Software Testing:** Unit, Integration, System, Acceptance Testing; Black-box vs White-box; Equivalence Partitioning; Boundary Value Analysis; Regression Testing.
2. **Verification vs Validation:** “Are we building the product right?” vs “Are we building the right product?”
3. **UML beyond Use Case:** Class Diagram, Sequence Diagram, Activity Diagram, State Machine Diagram; multiplicities and associations.
4. **Software Design and Architecture:** High Cohesion, Low Coupling, Layered Architecture, MVC, Client-Server, Design Patterns.
5. **Agile / Project Management:** Scrum roles and artifacts, Product/Sprint Backlogs, Sprint Review, Retrospective, User Stories, Acceptance Criteria, Story Points, Velocity, Risk Identification/Mitigation.
6. **Requirements Prioritization:** MoSCoW (Must/Should/Could/Won't Have).

Because the user says the exam uses a single large Scenario, any additional practice should integrate these as subquestions of one Scenario where syllabus evidence supports them.

### Example potential Testing question

A registration system permits an integer course count of 1 through 6. Boundary Value Analysis inputs might be `0, 1, 2, 5, 6, 7` with expected Invalid, Valid, Valid, Valid, Valid, Invalid. This is an illustrative exercise, not a recovered exam question.

## 5. Preferred Work deliverables

A useful Work session can create:

1. **Exam scope matrix**: confirmed topics vs unconfirmed predicted topics, chapter mappings, question formats, evidence/confidence.
2. **Scenario-based mock paper**: one rich Scenario, realistic stakeholder statements, with sections matching the observed question formats (including 4 FR + 4 NFR, clashes/questions, Stakeholder/Main Concern, Elicitation Technique/Why Useful, EARS, Traceability, high-risk Spiral justification, actor/use-case relationships, Low/Medium/High, maintenance classification, Ops/INVEST/good requirements/Data Drift MCQs, vague-to-verifiable rewriting).
3. **Answer key and marking rubric**: concise English answers and Chinese explanations, with ambiguity warnings where teaching materials are needed.
4. **Gap analysis against course slides**: especially Software Testing, UML diagrams, Architecture, Agile/Scrum, Verification/Validation, and the precise Waterfall/Agile/Spiral comparison table.
5. **Compact final-day cheat sheet**: memorization patterns and distinctions.

Do not assume that the previously generated `Software_Engineering_Exam_Review.md` is attached in the new Work conversation; this handoff is intended to stand alone.

## 6. Open questions to resolve only if useful

- Does the syllabus end at Software Testing, or do Maintenance/DevOps/MLOps follow Testing?
- What are the exact rows (especially **Time**) of the Waterfall/Agile/Spiral Low/Medium/High comparison?
- Which exact “Ops” appear in lecture slides?
- Are the additional predicted UML/Architecture/Testing topics within the examinable range?
- What is the original Scenario's domain, and can the user provide the full stakeholder statements or exam screenshots?

If these are unknown, proceed with clearly labeled assumptions rather than blocking all work.

## 7. Suggested first instruction in Work

> Use this handoff as the source of truth for my Software Engineering exam preparation. First organize the 17 observed topics by actual question format and confirmed evidence. Then build one complete Scenario-based mock exam and a separate answer key, emphasizing short-answer and table-filling questions. Clearly label any additional predicted topics, and ask for course slides only when they would materially improve accuracy. Keep technical terms and model answers in English, with Chinese explanations.
