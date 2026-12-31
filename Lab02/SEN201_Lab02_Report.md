# SEN 201 Lab 2: Software Processes, Maturity and Metrics (Alternative Study Copy)

**Name:** Salihu Abdulmajid  
**Matric Number:** 2025/1/103486SW

## 1. Objectives and Tools

**Objectives**

- Match software process models to project characteristics.
- Assess process maturity and plan an improvement.
- Calculate and interpret process metrics.

**Tools:** Laptop, Microsoft Word, Git and GitHub (**tag: lab-02**).

## 2. Exercise 1: Process Model Selection Matrix

| Project Profile             | Recommended Model | Requirement Stability                | Risk and Cadence                              | Justification                                                                       |
|-----------------------------|-------------------|--------------------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------|
| Online banking service      | Spiral            | Requirements may change              | High risk; repeated risk reviews and releases | Risk analysis at each cycle helps identify security and reliability concerns early. |
| Student course registration | Agile (Scrum)     | Changes with student and staff needs | Moderate risk; short development sprints      | Frequent demonstrations allow users to give feedback before features are finalised. |
| New AI study assistant      | Prototyping       | Initially unclear                    | High uncertainty; quick prototype reviews     | A working prototype helps stakeholders clarify functions and improve requirements.  |
| Payroll reporting system    | Waterfall         | Mostly fixed                         | Moderate risk; planned sequential stages      | A defined scope and clear records make a staged approach practical.                 |

## 3. Exercise 2: Process Maturity Assessment

Scenario: Developers follow personal habits, project tasks are not consistently tracked, changes are informal, and defects are fixed without examining their causes.

Assessment: Level 1 (Initial). Work is unpredictable because the team has not established consistent procedures that can be repeated across projects.

Improvement plan towards Level 2 (Managed)

1. Plan and monitor: Define tasks, estimate the effort required, assign responsibility and compare progress with the plan at regular meetings.
2. Manage requirements and changes: Record agreed requirements, review change requests and use version control to maintain traceable builds.
3. Strengthen quality practices: Apply shared coding rules, conduct peer reviews and record defects so that the team can follow up on them.

![Steps for improving process maturity]

Figure 1: Practical steps for improving process maturity

## 4. Exercise 3: Process Metrics

Data: 40 defects were recorded: 28 before release and 12 after release. Development required 160 person-hours, while corrections required 48 person-hours.

**Defect Removal Efficiency (DRE)**

DRE = (Defects detected before release / Total defects) × 100

DRE = (28 / 40) × 100 = 70%

**Rework Ratio**

Combined effort = Development effort + Rework effort = 160 + 48 = 208 person-hours.

Rework ratio = (Hours spent correcting work / Combined effort) × 100

Rework ratio = (48 / 208) × 100 = 23.1%

Interpretation: The 70% DRE indicates that 28 of the 40 defects were found internally, while 12 reached users. The 23.1% rework ratio shows the share of total recorded effort used for corrections.

## 5. Reflection on Engineering Trade-offs

Process models involve trade-offs. Spiral is useful when risks need repeated evaluation, while Waterfall supports projects with stable requirements and planned documentation. Agile encourages frequent feedback, and Prototyping helps clarify uncertain requirements. The choice should reflect project risk, change frequency and stakeholder availability.

## 6. Version Control Evidence

Repository: [https://github.com/abdulmajidsalihu22-source/SEN201](https://github.com/abdulmajidsalihu22-source/SEN201) (folder **Lab02**, tag **lab-02**).

Commits made while preparing this report:

- **9dd9d53**: Update SEN201_Lab02_Report.md
- **93e6619**: Add files via upload

Screenshots of the commit history and the lab-02 release:

![Commit history of the SEN201 repository]

Commit history of the SEN201 repository
