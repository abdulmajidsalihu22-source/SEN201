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

| Project Profile | Recommended Model | Requirement Stability | Risk and Cadence | Justification |
|---|---|---|---|---|
| Medical infusion control | **Spiral** | Fairly stable | Very high risk; iterative risk cycles with validated releases | Safety hazards are analysed and reduced in each cycle before building further. |
| University portal | **Agile (Scrum)** | Keep evolving | Moderate risk; 2–4 week sprints | Services can evolve through regular user feedback. |
| AI-assisted grading prototype | **Prototyping** | Unclear | High uncertainty; early, frequent demos | Stakeholders can try ideas early and clarify what they need. |
| Government tax module | **Waterfall** | Fixed scope | Low to moderate risk; one planned release | Sequential stages and documentation suit a well-defined scope. |

## 3. Exercise 2: Process Maturity Assessment

**Scenario:** The team relies on heroic individual effort, has no coding standards, does no root cause analysis and ships late builds without formal reviews.

**Rating: Level 1 (Initial).** Success depends on individuals rather than a repeatable process.

**Roadmap to Level 2 (Repeatable, called “Managed” in CMMI)**

1. **Plan and Track:** Record requirements, estimate work, assign owners and review progress weekly.
2. **Control Changes:** Use Git, manage requirement changes and keep repeatable, tagged builds.
3. **Assure Quality:** Adopt coding standards, review code before merging and log every defect.

![Improvement path from Level 1 to Level 2]

Figure 1: Improvement path from Level 1 to Level 2

## 4. Exercise 3: Process Metrics

**Data:** 40 total defects (28 found internally, 12 found by users); 160 person-hours coding; 48 person-hours fixing.

**Defect Removal Efficiency (DRE)**

DRE = (Defects found before release ÷ Total defects) × 100

DRE = (28 ÷ 40) × 100 = **70%**

**Rework Ratio**

Total effort = 160 + 48 = **208 person-hours**

Rework Ratio = (Rework effort ÷ Total effort) × 100

Rework Ratio = (48 ÷ 208) × 100 = **23.1%**

**Interpretation:** A DRE of **70%** means **30%** of defects escaped to users, so testing and reviews need to improve. A Rework Ratio of **23.1%** means too much effort goes into fixing rather than building.

## 5. Reflection on Engineering Trade-offs

Spiral and Waterfall give more control and documentation but respond more slowly to change. Agile and Prototyping give faster feedback but need active stakeholders and care to avoid uncontrolled scope or weak design.

## 6. Version Control Evidence

Repository: <https://github.com/abdulmajidsalihu22-source/SEN201> (folder **Lab02**, tag **lab-02**).

Commits made while preparing this report:

- **9dd9d53**: Update SEN201_Lab02_Report.md
- **93e6619**: Add files via upload

Screenshot of the commit history:

![Commit history of the SEN201 repository]

Figure 2: Commit history of the SEN201 repository
