# SEN201: Software Processes, Maturity and Metrics

**Name:** Salihu Abdulmajid
**Matric Number:** 2025/1/103486SW

## Objectives
- Match process models to project characteristics.
- Apply maturity levels to find process gaps.
- Calculate and interpret process metrics.

## Tools
Microsoft Word, SEN201 lecture concepts and the CMMI maturity levels.

## Exercise 1: Process Model Selection

| Project | Model | Requirements | Risk | Delivery |
|---|---|---|---|---|
| (a) Infusion control software | Spiral | Mostly stable; safety needs may be refined | Very high: errors can harm patients, so each cycle reduces hazards | One certified release after internal cycles |
| (b) University portal | Agile (Scrum) | Keep evolving | Moderate | Frequent releases in short sprints |
| (c) AI grading prototype | Prototyping | Unclear | High uncertainty about accuracy, fairness and user needs | Quick prototypes refined by feedback |
| (d) Tax reporting module | Waterfall | Fixed and set by regulation | Low to moderate | One planned release |

## Exercise 2: Maturity Assessment and Roadmap
The group is at CMMI Level 1 (Initial) because success depends on individual heroics rather than a repeatable process. To reach Level 2 (Managed):

1. **Plan and track:** record requirements, estimate work, assign responsibilities and check progress weekly.
2. **Control changes and quality:** use Git, agree basic coding standards and require a code review before merging.
3. **Measure and follow up:** log every defect, track late builds and DRE, and check that the agreed process is being followed.

**Figure 1: Three-step roadmap from Level 1 to Level 2**

Level 1: Initial (current)
↓
Step 1: Plan and track
↓
Step 2: Control changes and quality
↓
Step 3: Measure and follow up
↓
Level 2: Managed (target)

## Exercise 3: Process Metrics
DRE = 28 ÷ 40 × 100 = **70%**

Rework Ratio = 48 ÷ (160 + 48) × 100 = **23.1%**

A DRE of 70% means 30% of defects reached users, so reviews and testing need strengthening. The rework ratio shows that nearly a quarter of the effort went into fixing defects.

## Reflection on Engineering Trade-offs
Spiral and Waterfall give more control and documentation but respond more slowly to change. Agile and Prototyping give faster feedback but need active stakeholders and care to avoid uncontrolled scope or weak design.
