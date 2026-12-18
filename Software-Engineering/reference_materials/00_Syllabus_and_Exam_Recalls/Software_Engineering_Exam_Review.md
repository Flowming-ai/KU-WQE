# Software Engineering 考试复习清单

> 整理日期：2026-10-09  
> 来源：根据已观察到的试卷内容整理。**已确认**表示你明确看到了题型或答案；**待确认**表示具体题干、表格指标或选项尚不清楚。  
> 当前共 **17 个独立考点**；其中 Use Case Relationships 同时出现填列题与选择题。

## 一、全部考点与题型

| # | Topic | 题型 | 考试要求 / 备注 |
|---|---|---|---|
| 1 | EARS (Easy Approach to Requirements Syntax) | 简答 | 根据 Scenario 编写规范 Requirement；题型已确认 |
| 2 | Requirements Traceability | 简答 | 新增 Requirement 后如何追踪影响；已确认 |
| 3 | Functional / Non-Functional Requirements (FR/NFR) | 填列 | 从 Statements 提取 4 FR + 4 NFR；已确认 |
| 4 | Stakeholder Conflicts | 填列 | Statements that clash / Questions to ask (Who, What, How)；已确认 |
| 5 | Stakeholders & Main Concerns | 填列 | Stakeholder / Main Concern；已确认 |
| 6 | Requirements Elicitation | 填列 | Technique / Why Useful；已确认 |
| 7 | Characteristics of Good Requirements | 四选一 | 识别需求质量特征；已确认 |
| 8 | INVEST Properties | 四选一 | 识别 INVEST 属性；已确认 |
| 9 | High-Risk Project & Process Model | 简答 | 选什么 Model、它做什么、为什么适合；已确认 |
| 10 | Waterfall / Agile / Spiral Comparison | Low/Medium/High 填表 | 包含 Time 等 Criteria；具体行名待确认 |
| 11 | Actor / Secondary Actor | 简答 | 识别 Actor 及角色；已确认 |
| 12 | Use Case Identification | 判断 + 简答 | 判断描述是否为 Use Case 并解释；已确认 |
| 13 | UML Use Case Relationships: «include» / «extend» | 填列 + 选择 | 判断关系、选择正确关系描述；已确认 |
| 14 | Software Maintenance Types | 填列（类似选择） | Corrective / Adaptive / Perfective / Preventive；已确认 |
| 15 | Various Ops | 多道选择 | Ops 种类范围尚待确认 |
| 16 | Vague → Verifiable Requirement | 简答 | 把模糊需求改写为可验证需求；已确认 |
| 17 | Data Drift | 选择 | 你看到正确答案为 Data Drift；具体题干待确认 |

## 二、逐题复习要点

### 1. EARS — Easy Approach to Requirements Syntax

EARS 用固定句式规范 Requirements：

| Pattern | Template |
|---|---|
| Ubiquitous | The system shall ... |
| Event-driven | When `<trigger>`, the system shall ... |
| State-driven | While `<state>`, the system shall ... |
| Optional feature | Where `<feature is included>`, the system shall ... |
| Unwanted behaviour | If `<undesired condition>`, then the system shall ... |

例：When a user enters an incorrect password, the system shall display an error message.

### 2. Requirements Traceability（新增需求的问答题）

**参考英文答案：**

> Traceability helps identify the design components, code modules, and test cases affected when a new requirement is added. It supports change impact analysis and ensures that the new requirement is implemented and tested.

关键词：**Change Impact Analysis**, **Design**, **Implementation**, **Test Cases**, **Requirements Traceability Matrix (RTM)**。Forward Traceability 从 Requirement 追踪到后续工件；Backward Traceability 从后续工件追溯需求来源。

### 3. FR / NFR（4 + 4 填列）

- **Functional Requirement (FR)**：系统必须提供什么功能，例如 user login、course registration、report generation。
- **Non-Functional Requirement (NFR)**：系统质量或约束，例如 response time、availability、security、capacity。

| Example FR | Example NFR |
|---|---|
| The system shall allow users to reset their passwords. | The system shall respond to 95% of requests within 2 seconds under a specified load. |
| The system shall send registration confirmations. | The system shall achieve 99.9% monthly availability. |

优先用 **The system shall ...** 表述，并让 NFR 可测量。

### 4. Stakeholder Conflicts（两列）

| Statements that clash | Questions to ask (Who, What, How) |
|---|---|
| Students want to change courses at any time, but administrators require a fixed deadline. | **Who:** Which students and administrators should clarify this? **What:** Are exceptions to the deadline needed? **How:** Could an approval process handle late changes? |

右列应当是**具体的澄清问题**，不是只写解决方案。

### 5. Stakeholders & Main Concerns（两列）

| Stakeholder | Typical Main Concern |
|---|---|
| End User | Usability, functionality |
| Customer / Sponsor | Business value, cost |
| Developer | Technical feasibility |
| Project Manager | Schedule, budget |
| System Administrator | Reliability, maintainability |
| Security Officer | Security, privacy |

**实际答案以 Scenario 为准**，不能只机械套用。

### 6. Requirements Elicitation（Technique / Why Useful）

| Technique | Why Useful |
|---|---|
| Interviews | Obtain detailed requirements from individual stakeholders. |
| Questionnaires / Surveys | Gather feedback efficiently from many users. |
| Observation | Discover actual workflows and implicit requirements. |
| Workshops | Discuss conflicting requirements and build agreement. |
| Prototyping | Help stakeholders visualize and clarify uncertain requirements. |
| Document Analysis | Identify existing rules, processes and constraints. |
| Brainstorming | Generate and explore new ideas. |

### 7. Characteristics of Good Requirements（四选一）

| Characteristic | Meaning |
|---|---|
| Correct | Reflects actual stakeholder needs |
| Complete | Contains necessary information |
| Consistent | Does not contradict other requirements |
| Unambiguous | Has one clear interpretation |
| Feasible | Can realistically be implemented |
| Verifiable / Testable | Can be checked using objective criteria |
| Traceable | Can be linked to sources and downstream artifacts |
| Necessary | Has a justified purpose |

典型题："Only one interpretation" → **Unambiguous**。

### 8. INVEST Properties（四选一）

| Letter | Property |
|---|---|
| I | Independent |
| N | Negotiable |
| V | Valuable |
| E | Estimable |
| S | Small |
| T | Testable |

主要用于评估 Agile User Stories。

### 9. High-Risk Project（简答：Model / What / Why）

**Model：Spiral Model**。

**参考英文答案：**

> I would choose the Spiral Model. It is a risk-driven iterative process that repeatedly performs planning, risk analysis, development, and evaluation. It is suitable for high-risk projects because risks are identified and mitigated early in each iteration.

### 10. Waterfall / Agile / Spiral（Low / Medium / High）

以下是**常见教学比较，不是已核实的原题答案**。实际填表应以题目 Criteria 的准确措辞和课程定义为准。

| Criterion | Waterfall | Agile | Spiral |
|---|---|---|---|
| Flexibility | Low | High | High |
| Customer Involvement | Low | High | High |
| Emphasis on Risk Analysis | Low | Medium | High |
| Ability to Accommodate Changes | Low | High | High |
| Upfront Planning | High | Medium | High |

**Time** 需要先看它指的是 *Total Development Time*、*Time to First Delivery* 还是 *Time to Market*；不能只凭一个 Time 就给出固定的 Low/Medium/High。Cost 同样受项目规模和课程评价标准影响。

### 11. Actor / Secondary Actor（简答）

- **Actor**：与系统交互的外部角色，可以是人、其他系统或设备。
- **Primary Actor**：通过 Use Case 达成目标的主要角色。
- **Secondary / Supporting Actor**：为 Use Case 提供支持服务的外部角色。

例：在在线支付中，Customer 可能是 Primary Actor，Payment Gateway 可能是 Supporting Actor。角色取决于所讨论的系统边界和 Use Case。

### 12. Use Case Identification（判断 + 简答）

Use Case 描述系统如何通过与 Actor 交互，帮助 Actor 达成目标。

| Description | Is it a Use Case? | Why? |
|---|---|---|
| Student registers for a course | Yes | Actor goal achieved through system interaction |
| User resets a password | Yes | Goal-oriented system interaction |
| System uses a MySQL database | No | Implementation detail |
| System responds within 2 seconds | No | Non-Functional Requirement |

### 13. «include» / «extend»（填列 + 选择）

| Relationship | Meaning | UML Arrow Direction |
|---|---|---|
| «include» | Base Use Case incorporates required reusable behavior | Base → Included |
| «extend» | Extending Use Case conditionally adds behavior to a Base Use Case | Extending → Base |

注意：正确术语是 **extend**，不是 exclude。对于 extend，扩展行为通常是条件性的；不要仅靠日常语言中的“可选”二字判断，结合场景和 UML 定义。

### 14. Software Maintenance Types（分类填列）

| Type | Keyword | Example |
|---|---|---|
| Corrective | Fix bugs | Fix a login failure |
| Adaptive | Adapt to environmental change | Support a new OS |
| Perfective | Improve | Enhance performance or usability |
| Preventive | Prevent future problems | Refactor fragile code |

### 15. Various Ops（多道选择，范围待确认）

| Term | Key Idea |
|---|---|
| DevOps | Collaboration between Development and Operations |
| DevSecOps | Integrate Security into DevOps |
| MLOps | Deploy, monitor and maintain ML systems |
| GitOps | Use Git as the source of truth for operations and deployment |
| DataOps | Improve automation, quality and collaboration in data pipelines |

这些是**候选复习范围**，尚不能确认试卷具体出现哪些 Ops。

### 16. Vague Requirement → Verifiable Requirement（简答）

把 vague wording 改成 **observable / measurable / testable** 的要求。

| Vague Requirement | Verifiable Requirement |
|---|---|
| The system should be fast. | The system shall respond to 95% of requests within 2 seconds under a load of 500 concurrent users. |
| The system should be user-friendly. | At least 90% of first-time users shall complete registration within 3 minutes without assistance in a usability test. |
| The system should be reliable. | The system shall maintain 99.9% availability each calendar month. |
| The system should be secure. | The system shall lock an account for 15 minutes after five consecutive failed login attempts. |

**写法：Condition + System Behavior + Measurable Acceptance Criterion**。以上数字只是练习示例，真实项目需由 Stakeholders 确认。

### 17. Data Drift（选择）

**Data Drift**：模型输入数据的统计分布随时间发生变化。

| Term | Distinction |
|---|---|
| Data Drift | Input data distribution changes |
| Concept Drift | Relationship between input and target changes |
| Model Degradation | Predictive performance worsens |
| Data Leakage | Training/evaluation improperly uses unavailable information |

已知你看到的正确选项是 **Data Drift**，但具体题干尚不明确。

## 三、按题型复习

| 题型 | 考点编号 | 数量 |
|---|---|---|
| 简答题 | 1, 2, 9, 11, 16 | 5 |
| 填列 / 填表题 | 3, 4, 5, 6, 10, 13 | 6 |
| 判断 + 简答 | 12 | 1 |
| 选择 / 分类填列 | 7, 8, 14, 15, 17 | 5 |

> 第 13 题同时有额外的选择题形式，因此上表按独立考点计数，而非实际试题数量。

## 四、最后速记

- **High risk → Spiral Model**（risk-driven iterations）
- **EARS → The system shall ... / When ... / While ... / Where ... / If ... then ...**
- **Traceability → Change Impact Analysis → Design / Code / Test**
- **FR → What the system does; NFR → Quality / Constraints**
- **Stakeholder conflict → Identify clashing statements + Ask clarification questions**
- **Interview → Details; Survey → Many users; Observation → Real workflow; Workshop → Conflicts; Prototype → Unclear needs**
- **INVEST → Independent, Negotiable, Valuable, Estimable, Small, Testable**
- **Good Requirement → Unambiguous, Consistent, Complete, Feasible, Verifiable ...**
- **«include» → required reused behavior; «extend» → conditional extension**
- **Corrective → Fix; Adaptive → Adapt; Perfective → Improve; Preventive → Prevent**
- **Data Drift → Input distribution changes**
- **Vague → Verifiable → Quantify conditions, thresholds and outcomes**
