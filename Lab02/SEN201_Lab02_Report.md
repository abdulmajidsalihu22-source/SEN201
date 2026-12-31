# SEN 201 Lab 2: Software Processes, Maturity and Metrics

**Name:** Salihu Abdulmajid  
**Matric Number:** 2025/1/103486SW

## 1. Objectives and Tools

**Objectives**

- Match software process models to project characteristics.
- Assess process maturity and plan an improvement.
- Calculate and interpret process metrics.

**Tools:** Laptop, Microsoft Word, Git and GitHub (**tag: lab-02**).

## 2. Exercise 1: Process Model Selection Matrix

| Project Profile | Primary Model | Requirement Stability | Risk and Cadence | Justification |
|---|---|---|---|---|
| (a) Safety-critical medical infusion control software | V-Model | Stable and clearly specified | Very high risk; planned release after full verification | Each development stage is linked to testing, giving traceable evidence that safety requirements are met. |
| (b) University portal with evolving student services | Agile (Scrum) | Changing | Moderate risk; frequent releases in short sprints | Services can be added and refined using feedback from students and staff. |
| (c) Ambiguous AI-assisted grading prototype needing early stakeholder feedback | Prototyping | Unclear | High uncertainty about accuracy and fairness; rapid prototype reviews | Lecturers and students can try an early version and clarify requirements before full development. |
| (d) Fixed-scope government tax reporting module | Waterfall | Fixed | Moderate compliance risk; single planned delivery | A defined scope and formal documentation suit sequential stages and approvals. |

## 3. Exercise 2: Process Maturity Assessment

**Scenario:** The development group relies on heroic individual effort, lacks documented coding standards, rarely analyzes defect root causes, and ships late builds without formal reviews.

**Assessment:** Level 1 (Initial) on the 5-level scale. Success depends on individuals rather than a repeatable process.

**Improvement plan towards Level 2 (Managed)**

1. **Plan and monitor:** Break work into tasks, estimate effort, assign owners and check progress weekly so delays are seen early.
2. **Set standards and control changes:** Document coding standards, record agreed requirements and use version control for all changes and builds.
3. **Review and track defects:** Require peer review before each release, log every defect and record the root cause of serious ones.

![Steps for improving process maturity]

*Figure 1: Practical steps for improving process maturity*

## 4. Exercise 3: Process Metrics

**Data:** 40 total defects: 28 caught during internal reviews and testing, and 12 reported by users after release. Initial coding took 160 person-hours and fixing defects took 48 person-hours.

**Defect Removal Efficiency (DRE)**

DRE = (Defects detected before release / Total defects) × 100

DRE = (28 / 40) × 100 = 70%

**Rework Ratio**

Combined effort = Development effort + Rework effort = 160 + 48 = 208 person-hours

Rework ratio = (Hours spent correcting work / Combined effort) × 100

Rework ratio = (48 / 208) × 100 = 23.1%

**Interpretation:** A DRE of 70% means 30% of defects escaped to users, so reviews and testing need to be stronger. A rework ratio of 23.1% means almost a quarter of recorded effort went into fixing defects. Together they show that process quality needs improvement through earlier reviews, better testing and defect prevention.

## 5. Reflection on Engineering Trade-offs

Process models involve trade-offs. The V-Model gives strong verification for safety-critical work but is less flexible when requirements change. Waterfall suits stable, documented projects, Agile supports frequent feedback, and Prototyping clarifies uncertain requirements. The choice should reflect risk, requirement stability and delivery needs.

## 6. Version Control Evidence

Repository: [https://github.com/abdulmajidsalihu22-source/SEN201](https://github.com/abdulmajidsalihu22-source/SEN201) (folder **Lab02**, tag **lab-02**).

Commits made while preparing this report:

- **9dd9d53**: Update SEN201_Lab02_Report.md
- **93e6619**: Add files via upload

Screenshot of the commit history:

![Commit history of the SEN201 repository]

*Commit history of the SEN201 repository*
