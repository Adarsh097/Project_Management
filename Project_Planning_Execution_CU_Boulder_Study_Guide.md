# Project Planning and Execution — Complete Study Guide
**Course:** Project Planning and Execution
**University:** University of Colorado Boulder (Coursera)
**Instructor:** Christy Bozic, PhD, PMP
**Structure:** 4 Modules · 8 Graded Quizzes · 4 Peer Reviews · ~27 hours total
**Recommended pace:** 3 weeks at ~10 hours/week

---

## TABLE OF CONTENTS

1. Course Overview
2. Beginner-to-Advanced Learning Plan (Daily/Weekly)
3. Detailed Topic Explanations (every concept tested) — including all formulas
4. Exam-Oriented Preparation (high-yield Q&A)
5. Hands-on Practice (peer-review prep)
6. Revision Strategy & Cheat Sheet
7. Mock Tests with Answers & Explanations
8. Time Management Plans (7 / 15 / 30 days)
9. Confidence Booster Tips
10. Final Goal Checklist

---

## 1. COURSE OVERVIEW

### What this course is really about
This is the **second course** in CU Boulder's Project Management Specialization. Course 1 taught you how to *initiate* a project (charter, stakeholders, scope). This course teaches you how to actually *plan and execute* it — the technical core of traditional (predictive/Waterfall) project management.

You'll graduate able to:
- Build a project schedule (activities, sequencing, durations, network diagrams, Gantt charts)
- Estimate costs and create a defensible budget
- Use **Earned Value Management (EVM)** to track performance
- Manage procurement and contracts
- Identify, analyze, and respond to risks
- Apply quality management and close out projects

### High-yield exam topics
The 8 quizzes and 4 peer reviews concentrate heavily on these areas:

- **Schedule mechanics:** Define → Sequence → Estimate → Develop → Control
- **Network diagrams** (PDM, AON), dependencies (FS, SS, FF, SF), leads & lags
- **Estimating techniques:** Analogous, Parametric, Bottom-Up, Three-Point/PERT
- **PERT formula and standard deviation**
- **Critical Path Method (CPM), float/slack**
- **Schedule compression:** Crashing vs Fast-Tracking
- **Earned Value Management (EVM)** — formulas are heavily tested
- **Cost types:** Fixed, Variable, Direct, Indirect, Sunk
- **Procurement contract types:** Fixed-Price, Cost-Reimbursable, T&M
- **Risk Register, Risk Report, qualitative vs quantitative analysis**
- **Risk responses:** Avoid, Transfer, Mitigate, Accept (negative); Exploit, Share, Enhance, Accept (positive)
- **Quality:** PDCA, Cost of Quality, QA vs QC
- **Project closure:** post-mortem, lessons learned

---

## 2. BEGINNER-TO-ADVANCED LEARNING PLAN

The course is designed for **3 weeks at 10 hrs/week**. Below is a 21-day plan that takes you from zero to confident pass.

### WEEK 1 — Module 1: Project Schedule

| Day | Focus | Hours |
|-----|-------|-------|
| 1 | Course intro, lifecycle, schedule management overview videos | 1.5 |
| 2 | Define & Sequence activities (videos + readings) + Leads/Lags | 2 |
| 3 | Estimating durations: Analogous, Parametric, Bottom-Up | 2 |
| 4 | Three-Point Estimating & PERT (practice the formula) | 2 |
| 5 | Network Diagram + Critical Path Method | 2 |
| 6 | Schedule Baseline, Gantt Chart, Controlling, Compressing | 2 |
| 7 | **Take Quiz 1 (Define/Sequence) + Quiz 2 (Duration & Scheduling)** + Submit Schedule peer review | 2 |

### WEEK 2 — Module 2 & 3: Budget, Procurement, Risk

| Day | Focus | Hours |
|-----|-------|-------|
| 8 | Cost Management overview + Cost types + Estimating Tools | 2 |
| 9 | **Earned Value Management — full deep dive (longest reading: 90 min)** | 2.5 |
| 10 | Determine Budget + Make-or-Buy + Procurement Documents | 2 |
| 11 | Contract types + Vendor Evaluation + Supplier Mgmt | 2 |
| 12 | **Take Quiz 3 (Budgeting & EVM) + Quiz 4 (Procurement)** + Submit Cost Mgmt peer review | 2 |
| 13 | Risk identification + Risk Management Plan + Risk Register | 2 |
| 14 | Quantitative Risk Analysis + Responses + Monitoring | 2 |

### WEEK 3 — Module 3 & 4: Risk Closure, Quality, Project Closure

| Day | Focus | Hours |
|-----|-------|-------|
| 15 | **Take Quiz 5 (Project Risks) + Quiz 6 (Analyzing & Responding)** + Submit Risk Register peer review | 2 |
| 16 | Quality Management overview + Quality Characteristics | 1.5 |
| 17 | Cost of Quality + Quality Policy | 1.5 |
| 18 | Quality Assurance vs Quality Control + PDCA | 1.5 |
| 19 | Controlling Change + Issue Log + Closing the Project | 2 |
| 20 | **Take Quiz 7 (Quality) + Quiz 8 (Issues & Closing)** + Submit Post-Mortem peer review | 2 |
| 21 | Cheat-sheet revision + both mock tests + retake any failed quiz | 3 |

If you only have a week, see Section 8 for a compressed plan.

---

## 3. DETAILED EXPLANATION OF EVERY TOPIC

### MODULE 1 — PROJECT SCHEDULE

#### 3.1 Project Schedule Management — The 6-Step Process

1. **Plan Schedule Management** — Define the policies and procedures
2. **Define Activities** — Break work packages into specific tasks
3. **Sequence Activities** — Determine the order using dependencies
4. **Estimate Activity Durations** — How long each task will take
5. **Develop Schedule** — Combine all into the baseline
6. **Control Schedule** — Monitor and update

#### 3.2 Define Activities

Inputs come from the **Work Breakdown Structure (WBS)** developed in Course 1. You break each work package into actionable activities with:
- Activity ID
- Activity description
- Required predecessors/successors
- Resources needed
- Estimated duration

**Output:** Activity List + Activity Attributes + Milestone List (zero-duration markers like "Phase 1 complete").

#### 3.3 Sequence Activities — Dependencies

Four types of logical relationships in the **Precedence Diagramming Method (PDM):**

| Dependency | Meaning | Example |
|------------|---------|---------|
| **Finish-to-Start (FS)** | Predecessor must finish before successor starts | Foundation must be poured BEFORE walls are built (most common, ~90%) |
| **Start-to-Start (SS)** | Both start together | Pouring concrete and leveling start at the same time |
| **Finish-to-Finish (FF)** | Both finish together | Testing finishes when documentation finishes |
| **Start-to-Finish (SF)** | Successor finishes when predecessor starts | New shift starts when old shift ends (rare) |

Also classified by source:
- **Mandatory** ("hard logic") — physically required (e.g., walls before roof)
- **Discretionary** ("soft logic") — best practice or preference
- **External** — imposed by outside parties (e.g., vendor delivery)
- **Internal** — within project team's control

#### 3.4 Leads and Lags

- **Lead** = overlap (negative time) — successor starts BEFORE predecessor finishes
  - Example: "Start landscaping 5 days before construction is complete" → FS - 5 days
- **Lag** = wait (positive time) — successor must wait after predecessor
  - Example: "Wait 7 days for concrete to cure before painting" → FS + 7 days

#### 3.5 Estimating Durations — 4 Techniques

##### Analogous Estimating
- Uses **historical data** from a similar past project
- Top-down, fast, less accurate
- Best when you have limited info early in planning
- *Example:* "The last website redesign took 6 weeks, so this one will take ~6 weeks"

##### Parametric Estimating
- Uses a **statistical relationship** (rate × quantity)
- More accurate than analogous when data is available
- *Example:* "Concrete pouring = 2 hours per cubic meter × 50 cubic meters = 100 hours"

##### Bottom-Up Estimating
- Estimate each task individually, then **roll up** to total
- Most accurate but most time-consuming
- Use when you have detailed scope (later in planning)

##### Three-Point Estimating (PERT)
- Acknowledges uncertainty by capturing 3 estimates per activity:
  - **O** = Optimistic
  - **M** = Most Likely
  - **P** = Pessimistic
- Uses a weighted average to produce one expected duration

**The PERT Formula (memorize):**

> **PE = (O + 4M + P) / 6**

**Standard Deviation:**

> **σ = (P − O) / 6**

**Example:** A task is estimated at O=4 days, M=6 days, P=14 days.
- PE = (4 + 4(6) + 14) / 6 = (4 + 24 + 14) / 6 = 42/6 = **7 days**
- σ = (14 − 4) / 6 = 10/6 = **1.67 days**

The 3 estimates can also be averaged simply as **Triangular** (O + M + P) / 3 — but PERT is the weighted, more common version.

#### 3.6 Network Diagram & Critical Path Method (CPM)

A network diagram visually maps activities and their dependencies (most courses use the **Activity-on-Node (AON)** style — boxes connected by arrows).

**Critical Path** = the longest continuous path through the network. It determines the **shortest possible project duration**. Any delay on a critical path activity delays the whole project.

**Float (or Slack)** = the amount of time an activity can be delayed without delaying the project.

> **Total Float = Late Finish − Early Finish** (or Late Start − Early Start)
>
> **Free Float** = how much an activity can be delayed without delaying its successor

Activities on the critical path have **zero float**.

**Example walkthrough:**

Activities: A(3d) → B(5d) → D(4d) → END
            A(3d) → C(2d) → D(4d) → END

- Path 1: A + B + D = 3 + 5 + 4 = **12 days** ← Critical Path
- Path 2: A + C + D = 3 + 2 + 4 = 9 days

Activity C has 12 − 9 = **3 days of float**. Activities A, B, D are on critical path with 0 float.

**Forward Pass** calculates Early Start (ES) and Early Finish (EF) — going left-to-right.
**Backward Pass** calculates Late Start (LS) and Late Finish (LF) — going right-to-left.

#### 3.7 Schedule Baseline & Gantt Chart

- **Schedule baseline** = the approved version of the schedule used to measure performance (cannot be changed without formal change control).
- **Gantt chart** = horizontal bar chart showing tasks on the timeline. Most popular schedule visualization.
- **Milestone chart** = simpler, shows only milestones (zero-duration events).

#### 3.8 Controlling the Schedule

Tools for monitoring and managing schedule changes:
- Variance analysis (Schedule Variance — covered in EVM)
- Trend analysis
- Schedule forecasts
- What-if scenario analysis
- Resource leveling
- **Change requests** through the integrated change control process

#### 3.9 Compressing the Project Schedule

Two techniques to shorten duration:

| Technique | What it is | Trade-off |
|-----------|-----------|-----------|
| **Crashing** | Add resources (people, equipment, overtime) to critical path activities | Increases COST |
| **Fast-Tracking** | Run sequential activities in parallel | Increases RISK & possible rework |

> **Exam tip:** Crashing = costs more $$. Fast-tracking = more risk. Both only target the **critical path** — compressing non-critical activities does nothing.

---

### MODULE 2 — PROJECT BUDGET AND PROCUREMENT

#### 3.10 Project Cost Management — The 4 Processes

1. **Plan Cost Management** — How costs will be planned, structured, and controlled
2. **Estimate Costs** — Approximate the monetary resources needed
3. **Determine Budget** — Aggregate costs into the cost baseline
4. **Control Costs** — Monitor and manage changes

#### 3.11 Cost Types You Must Know

| Cost Type | Definition | Example |
|-----------|-----------|---------|
| **Direct** | Directly attributable to the project | Project team salaries, materials |
| **Indirect** | Shared across multiple projects | Office rent, utilities, admin |
| **Fixed** | Doesn't change with output | Equipment lease, software license |
| **Variable** | Changes with output/usage | Hourly labor, raw materials |
| **Sunk** | Already spent — irrelevant to future decisions | Money spent on a cancelled prototype |

**Key principle:** Sunk costs should NEVER influence go/no-go decisions.

#### 3.12 Estimating Tools (same techniques as scheduling, applied to cost)

- **Analogous** — based on similar past projects (top-down)
- **Parametric** — rate × quantity (e.g., $200/sq ft × 1,000 sq ft = $200K)
- **Bottom-Up** — sum of individual activity costs (most accurate)
- **Three-Point/PERT** — same formula: **(O + 4M + P) / 6**
- **Reserve Analysis** — adding contingency reserves for known risks

**Levels of Accuracy (in PMI conventions):**
- **Rough Order of Magnitude (ROM):** -25% to +75% (very early)
- **Budget Estimate:** -10% to +25% (mid-planning)
- **Definitive Estimate:** -5% to +10% (detailed planning)

#### 3.13 Determining the Project Budget

**Cost Baseline** = approved version of time-phased project budget (excludes management reserves).

**The build-up:**
```
Activity Cost Estimates
        ↓
Work Package Estimates
        ↓
Control Account Estimates
        ↓
Cost Baseline
        +  Management Reserve
        =  Project Budget
```

- **Contingency Reserve** = for KNOWN risks (in cost baseline). Controlled by PM.
- **Management Reserve** = for UNKNOWN risks (above baseline). Requires management approval to use.

#### 3.14 Earned Value Management (EVM) — Critical & Heavily Tested

EVM integrates scope, schedule, and cost into a single performance system.

**The 3 core measurements:**

| Term | Abbrev. | Meaning |
|------|---------|---------|
| **Planned Value** | PV | Budgeted cost of work SCHEDULED to be done |
| **Earned Value** | EV | Budgeted cost of work ACTUALLY done |
| **Actual Cost** | AC | Real money spent on work done |

**The 4 variances and indices:**

> **Cost Variance: CV = EV − AC**
> - Positive = under budget
> - Negative = over budget
>
> **Schedule Variance: SV = EV − PV**
> - Positive = ahead of schedule
> - Negative = behind schedule
>
> **Cost Performance Index: CPI = EV / AC**
> - >1 = under budget; <1 = over budget
>
> **Schedule Performance Index: SPI = EV / PV**
> - >1 = ahead of schedule; <1 = behind schedule

**Forecasting formulas:**

> **Estimate at Completion (EAC):** EAC = BAC / CPI
> *(assumes current cost performance continues)*
>
> **Estimate to Complete (ETC):** ETC = EAC − AC
>
> **Variance at Completion (VAC):** VAC = BAC − EAC
>
> **To-Complete Performance Index (TCPI):** TCPI = (BAC − EV) / (BAC − AC)

Where **BAC = Budget at Completion** = total approved budget.

**Worked Example (read carefully — this is what gets tested):**

A project has BAC = $100,000 over 10 months. At the end of month 4:
- PV = $40,000 (planned to have done $40K worth of work)
- EV = $30,000 (actually completed $30K worth of work)
- AC = $35,000 (spent $35K so far)

Calculations:
- **CV** = EV − AC = 30,000 − 35,000 = **−$5,000** (over budget)
- **SV** = EV − PV = 30,000 − 40,000 = **−$10,000** (behind schedule)
- **CPI** = EV/AC = 30,000/35,000 = **0.857** (getting $0.86 of work for every $1 spent)
- **SPI** = EV/PV = 30,000/40,000 = **0.75** (working at 75% of planned pace)
- **EAC** = BAC/CPI = 100,000/0.857 = **$116,667** (forecasted final cost)
- **VAC** = BAC − EAC = 100,000 − 116,667 = **−$16,667** (will overrun by $16.7K)

**Memory aid:**
- EV is the **hero** of every formula — it's always first.
- Subtract → variance ($ amount). Divide → index (ratio).
- "**E**xceeds 1 = **E**xcellent" for indices.

#### 3.15 Make-or-Buy Decisions

Decide whether to build internally or procure externally. Consider:
- Cost (short-term and long-term)
- In-house expertise
- Strategic importance (don't outsource core competencies)
- Capacity & timeline
- Risk transfer
- Quality control

#### 3.16 Procurement Documents (the alphabet soup)

| Doc | Stands for | Use |
|-----|-----------|-----|
| **RFI** | Request for Information | Gather general info from sellers |
| **RFQ** | Request for Quotation | Get prices when you know exactly what you need |
| **RFP** | Request for Proposal | Solicit detailed solutions when need is complex |
| **IFB** | Invitation for Bid | Sealed competitive bidding |
| **SOW** | Statement of Work | Detailed description of what's to be delivered |

#### 3.17 Contract Types — Heavily Tested

| Contract Type | Risk to Buyer | Risk to Seller | When to Use |
|---------------|---------------|----------------|-------------|
| **Fixed-Price (FP / FFP)** | Low | High | Scope is clear & stable |
| **Fixed-Price Incentive Fee (FPIF)** | Low | Medium | Adds incentive for performance |
| **Fixed-Price Economic Adjustment (FP-EPA)** | Low-Med | Medium | Long-term contracts with inflation risk |
| **Cost Plus Fixed Fee (CPFF)** | High | Low | Scope unclear; pay actual costs + fixed fee |
| **Cost Plus Incentive Fee (CPIF)** | High | Medium | Costs uncertain but want to share savings |
| **Cost Plus Award Fee (CPAF)** | High | Low | Subjective performance evaluation |
| **Time & Materials (T&M)** | Med-High | Low-Med | Small jobs, urgent staffing, undefined scope |

> **Key trade-off:** As the buyer takes on more risk (cost-reimbursable), the seller takes on less. Fixed-price flips it.

#### 3.18 Evaluating Vendors

Common selection criteria:
- Technical capability
- Price
- Risk profile
- Past performance / references
- Financial stability
- Production capacity
- Warranty terms
- Cultural fit

Use a **weighted scoring model** to compare objectively.

#### 3.19 Supplier Relationship Management (SRM)

Going beyond transactional purchasing — building strategic partnerships:
- Joint planning
- Shared performance metrics (KPIs)
- Regular business reviews
- Continuous improvement programs
- Relationship governance

---

### MODULE 3 — RISK PLANNING AND MANAGEMENT

#### 3.20 What Is a Project Risk?

A **risk** is an uncertain event or condition that, if it occurs, has a positive (opportunity) or negative (threat) effect on project objectives.

> Key insight: Risks are NOT problems. **A problem has happened; a risk might happen.**

#### 3.21 The 7-Step Risk Management Process

1. **Plan Risk Management** — Define how risk will be managed
2. **Identify Risks** — List all potential risks
3. **Perform Qualitative Risk Analysis** — Prioritize by P × I (probability × impact)
4. **Perform Quantitative Risk Analysis** — Numerically analyze top risks
5. **Plan Risk Responses** — Decide how to handle each
6. **Implement Risk Responses** — Execute the plans
7. **Monitor Risks** — Track, identify new risks, re-evaluate

#### 3.22 Identifying Risks — Common Techniques

- **Brainstorming** with team and stakeholders
- **Delphi technique** — anonymous expert input rounds
- **SWOT analysis** — Strengths, Weaknesses, Opportunities, Threats
- **Checklists** from past projects
- **Assumption analysis** — examine project assumptions for hidden risks
- **Documentation review**
- **Interviews** with experts
- **Root cause analysis** (e.g., fishbone/Ishikawa diagram)

#### 3.23 The Risk Register

The central artifact for risk management. Contains:
- Risk ID
- Description (cause → event → impact)
- Category (technical, external, organizational, etc.)
- Probability (typically rated 1–5 or low/med/high)
- Impact (1–5 or low/med/high)
- **Risk Score = Probability × Impact**
- Risk Owner
- Response strategy
- Trigger conditions
- Status

#### 3.24 The Risk Report

A higher-level document summarizing:
- Overall project risk exposure
- Top risks
- Risk trends
- Summary of responses

#### 3.25 Qualitative vs Quantitative Risk Analysis

**Qualitative (always done first):**
- Subjective: rate Probability × Impact
- Use a **probability-impact matrix** (heat map)
- Quick, cheap; use for ALL risks

**Quantitative (only for top risks):**
- Numerical analysis using techniques like:
  - **Expected Monetary Value (EMV)** = Probability × Impact ($)
  - **Decision tree analysis**
  - **Monte Carlo simulation** (probabilistic schedule/cost analysis)
  - **Sensitivity analysis** (tornado diagrams)

**EMV Worked Example:**
Risk: Vendor delivery delay. Probability = 30%, Impact = $50,000 cost overrun.
EMV = 0.30 × $50,000 = **$15,000** (set aside as contingency for this risk)

#### 3.26 Risk Response Strategies

##### For NEGATIVE risks (threats):

| Strategy | Definition | Example |
|----------|-----------|---------|
| **Avoid** | Eliminate the cause | Change scope to remove the risk entirely |
| **Transfer** | Shift risk to a third party | Buy insurance; warranty; sub-contract |
| **Mitigate** | Reduce probability or impact | Add testing; train team; build redundancy |
| **Accept** | Acknowledge & take no proactive action | Note in register; reserve contingency |

##### For POSITIVE risks (opportunities):

| Strategy | Definition | Example |
|----------|-----------|---------|
| **Exploit** | Make sure it happens | Assign best resources to capture upside |
| **Share** | Partner to capture jointly | Joint venture |
| **Enhance** | Increase probability or impact | Invest in efforts that drive the opportunity |
| **Accept** | Take it if it happens | Benefit if it materializes; no action otherwise |

> **Memory trick:** Negative = "**A**ll **T**rusty **M**anagers **A**ccept" (Avoid, Transfer, Mitigate, Accept). Positive = "**E**very **S**uccess **E**arns **A**pplause" (Exploit, Share, Enhance, Accept).

#### 3.27 Active vs Passive Acceptance

- **Passive Acceptance** = no action, just monitor
- **Active Acceptance** = create a contingency plan/reserve in case the risk materializes

#### 3.28 Risk Triggers & Monitoring

A **trigger** is a leading indicator — an early warning sign that a risk is about to occur. Examples: a vendor missing a status report, scope change requests piling up, code defect rate rising.

Monitoring includes:
- Risk reassessment (regular reviews)
- Risk audits
- Variance and trend analysis
- Reserve analysis
- Status meetings

---

### MODULE 4 — QUALITY MANAGEMENT & COMPLIANCE

#### 3.29 Project Quality Management — The 3 Processes

1. **Plan Quality Management** — Identify quality requirements & standards
2. **Manage Quality (QA)** — Translate plan into auditable activities
3. **Control Quality (QC)** — Monitor outputs to verify they meet requirements

#### 3.30 Quality Characteristics — Definitions

- **Quality** — Degree to which the project fulfills requirements (per ISO definition)
- **Grade** — Category for items with same functional use but different technical characteristics
- **Precision** — Repeatability of measurements
- **Accuracy** — Closeness to the true value

> **Critical distinction:** Low quality is ALWAYS bad. Low grade can be acceptable (a budget car can be high quality and low grade — if it does what it promises reliably).

#### 3.31 Quality Assurance (QA) vs Quality Control (QC)

| Aspect | QA | QC |
|--------|----|----|
| Focus | Process | Product |
| Goal | Prevent defects | Detect defects |
| Activities | Audits, training, process improvement | Inspections, testing, measurements |
| When | During execution | At deliverable points |
| Question answered | "Are we doing the right things?" | "Did we make it right?" |

#### 3.32 Cost of Quality (COQ)

Total cost of all quality-related activities. Two main buckets:

**Cost of Conformance (good investment):**
- **Prevention costs** — training, process documentation, equipment
- **Appraisal costs** — testing, inspections, audits

**Cost of Non-Conformance (cost of poor quality):**
- **Internal failure costs** — rework, scrap (caught before delivery)
- **External failure costs** — warranty claims, recalls, liability, reputation damage (caught by customer)

> **Key principle:** Investing in conformance (prevention + appraisal) is far cheaper than paying for non-conformance.

#### 3.33 Quality Tools & Techniques

- **Pareto chart** (80/20 rule) — focus on the few causes producing most defects
- **Fishbone (Ishikawa) diagram** — root cause analysis (categories: People, Process, Materials, Equipment, Environment, Measurement)
- **Control chart** — track process variation over time, identify out-of-control conditions
- **Scatter diagram** — relationship between two variables
- **Flowchart** — visualize a process
- **Check sheet** — count occurrences
- **Histogram** — distribution of data

#### 3.34 PDCA Cycle (Deming/Shewhart)

The continuous improvement loop:

> **Plan → Do → Check → Act → (back to Plan)**

- **Plan** — Establish objectives & processes
- **Do** — Implement on a small scale
- **Check** — Measure results vs expectations
- **Act** — Standardize what works; revise what doesn't

Foundation of total quality management (TQM), Six Sigma, and Lean.

#### 3.35 Quality Policy

The organization's overall quality intentions and direction, formally expressed by leadership. Becomes part of the project's quality management plan.

#### 3.36 Controlling Change — Integrated Change Control

ALL changes (scope, schedule, cost, quality) flow through a defined change control process:

1. **Change requested** (anyone can submit)
2. **Logged** in change log
3. **Evaluated** — impact on scope/cost/schedule/risk/quality
4. **Reviewed** by Change Control Board (CCB)
5. **Decision** — Approve / Reject / Defer
6. **Communicated** to stakeholders
7. **Implemented** if approved
8. **Documented** & baselines updated

> **Exam tip:** No change is implemented without going through this process. The PM doesn't unilaterally approve changes.

#### 3.37 Issue Log

Tracks problems that need resolution. Difference from risk: a risk *might* happen; an issue *has* happened.

Issue log fields: ID, description, date raised, owner, priority, status, target resolution, actual resolution.

#### 3.38 Closing the Project

The last project process group. Activities include:

1. **Confirm** all work is complete and meets acceptance criteria
2. **Obtain formal acceptance** (sign-off) from sponsor/customer
3. **Transition** the deliverable (handover, training)
4. **Release** the team & resources
5. **Close out contracts** with vendors
6. **Conduct project post-mortem / lessons learned**
7. **Archive** project documents
8. **Celebrate** success with the team

#### 3.39 Project Post-Mortem (Lessons Learned)

A structured retrospective at project end (or at major milestones).

Format typically uses these prompts:
- What went well? (continue)
- What didn't go well? (stop/avoid)
- What would we do differently? (start)
- What surprised us?
- Action items for the next project

The output goes into the **lessons learned repository** (organizational process asset) for future projects.

#### 3.40 Knowledge Management

Capturing both **explicit knowledge** (documents, templates, data) and **tacit knowledge** (experience, intuition, relationships) so future projects benefit. Methods include:
- Lessons learned database
- Communities of practice
- Mentoring programs
- Wikis and documentation hubs
- Storytelling sessions

---

## 4. EXAM-ORIENTED PREPARATION

### 4.1 High-frequency exam questions (with answers)

**Q1.** What does the PERT formula calculate?
**A.** Expected duration: **PE = (O + 4M + P) / 6**.

**Q2.** A task has O=4, M=8, P=18 days. What's the PERT estimate?
**A.** (4 + 32 + 18) / 6 = 54/6 = **9 days**.

**Q3.** What is the standard deviation formula in PERT?
**A.** **σ = (P − O) / 6**.

**Q4.** What is the critical path?
**A.** The longest path through the network diagram; determines the shortest possible project duration.

**Q5.** What is float (slack)?
**A.** The amount of time an activity can be delayed without delaying the project (or successor for free float).

**Q6.** What is the float of activities on the critical path?
**A.** **Zero**.

**Q7.** What's the difference between crashing and fast-tracking?
**A.** **Crashing** adds resources (increases cost). **Fast-tracking** runs activities in parallel (increases risk).

**Q8.** Define EV, PV, AC.
**A.** EV = budgeted value of work done; PV = budgeted value of work scheduled; AC = actual money spent.

**Q9.** What is CPI and what does CPI = 1.2 mean?
**A.** CPI = EV/AC. **1.2 means under budget** — getting $1.20 of work for every $1 spent.

**Q10.** A project has BAC = $200,000, CPI = 0.8. What is EAC?
**A.** EAC = BAC/CPI = 200,000 / 0.8 = **$250,000**.

**Q11.** What's the most common type of dependency?
**A.** **Finish-to-Start (FS)**.

**Q12.** When is a Fixed-Price contract preferred?
**A.** When the scope is well-defined and stable.

**Q13.** Who carries more risk in a Cost-Plus contract — buyer or seller?
**A.** The **buyer** (because total cost is uncertain).

**Q14.** Name the 4 negative risk responses.
**A.** **Avoid, Transfer, Mitigate, Accept.**

**Q15.** What's the difference between QA and QC?
**A.** QA = process focused, prevent defects (audits, training). QC = product focused, detect defects (inspections, testing).

**Q16.** What does the Pareto principle say?
**A.** Roughly **80% of effects come from 20% of causes** — focus on the vital few.

**Q17.** What is PDCA?
**A.** **Plan-Do-Check-Act** — Deming's continuous improvement cycle.

**Q18.** What's the difference between a contingency reserve and a management reserve?
**A.** Contingency = for known risks (in cost baseline, controlled by PM). Management reserve = for unknown risks (above baseline, requires management approval).

**Q19.** What is a sunk cost and how should it influence decisions?
**A.** Money already spent that **cannot be recovered**. It should NOT influence future decisions.

**Q20.** What goes in the Risk Register?
**A.** Risk ID, description, category, probability, impact, score (P×I), owner, response strategy, triggers, status.

### 4.2 Common Mistakes to Avoid

1. **Confusing PV, EV, AC** — Practice with examples until they're automatic. EV is always the hero.
2. **Assuming negative variance = bad math** — It's a *result*, not an error. CV negative = over budget; SV negative = behind schedule.
3. **Mixing up CPI > 1 vs < 1** — >1 is GOOD (efficient). <1 is BAD (over).
4. **Calling crashing and fast-tracking interchangeable** — They aren't. Crashing = cost. Fast-tracking = risk.
5. **Forgetting that float can be negative** — In a behind-schedule project, the late finish can be earlier than the early finish, producing negative float (a problem).
6. **Saying "all risks are bad"** — Risks include opportunities (positive risks).
7. **Skipping qualitative analysis** — You always do qualitative first to filter, then quantitative on the top risks.
8. **Treating sunk costs as relevant** — They never are.
9. **Letting the PM unilaterally approve scope changes** — All changes go through integrated change control.
10. **Confusing QA (process) with QC (product)** — Audit = QA. Test = QC.
11. **Forgetting management reserves are NOT in the cost baseline** — They sit above it.
12. **Picking a contract type by gut** — Match contract type to scope clarity & risk tolerance.

### 4.3 Peer-Review Assignments — What Top Scorers Do

**Peer Review 1: Project Schedule (Module 1)**
- Pick a real or realistic project
- List at least 10 activities with IDs and descriptions
- Show dependencies (FS / SS / etc.)
- Apply at least one estimating technique explicitly
- Build a simple network diagram OR Gantt chart
- Identify the critical path and explain how you found it

**Peer Review 2: Project Cost Management (Module 2)**
- Provide a cost estimate using AT LEAST 2 estimating techniques
- Show the cost baseline build-up (activities → work packages → baseline)
- Include contingency AND management reserves (clearly distinguished)
- Bonus credit: show a small EVM scenario with PV, EV, AC at one point in the project

**Peer Review 3: Risk Register (Module 3)**
- Identify a minimum of 8–10 risks (mix of negative and positive)
- Use a probability-impact matrix or score
- Specify a response strategy for each (one of the 4 standard ones per polarity)
- Assign a risk owner
- Include trigger conditions where possible

**Peer Review 4: Project Post-Mortem (Module 4)**
- Choose a real project (or simulate one)
- Use a structured format: What went well / What didn't / Lessons learned / Action items
- Reference quality outcomes (defect rates, rework, customer satisfaction)
- Identify at least 3 process improvements for next time
- Show how lessons would be captured for organizational use

---

## 5. HANDS-ON PRACTICE

### 5.1 Mini-Projects to Solidify Learning

**Project A — Build a Mini Network Diagram (1 hour)**
Activities: Plan(2d) → Design(5d) → Build(8d) → Test(3d) → Deploy(1d)
Side path: Plan(2d) → Procure(6d) → Build(8d)
- Calculate the path durations
- Identify the critical path
- Compute float for the non-critical activity

**Project B — PERT in Action (30 mins)**
For a "Renovate kitchen" project, estimate 5 tasks with O/M/P, then compute PE and σ for each.

**Project C — Run an EVM Scenario (1 hour)**
Imagine a $50,000 project planned over 5 months. At month 3:
- Planned work: 60% complete → PV = $30,000
- Actual work done: 50% complete → EV = $25,000
- Cash spent: $28,000 → AC = $28,000

Calculate CV, SV, CPI, SPI, EAC, ETC, VAC. Interpret what each says about the project.

**Solution check:**
- CV = 25,000 − 28,000 = **−$3,000** (over budget)
- SV = 25,000 − 30,000 = **−$5,000** (behind schedule)
- CPI = 25,000/28,000 = **0.893**
- SPI = 25,000/30,000 = **0.833**
- EAC = 50,000/0.893 = **$55,991**
- ETC = 55,991 − 28,000 = **$27,991**
- VAC = 50,000 − 55,991 = **−$5,991** (overrun forecast)

**Project D — Build Your Own Risk Register (1 hour)**
For "Move to a new apartment in 6 weeks":
- List 10 risks (mix positive & negative)
- Score each P × I
- Pick a response strategy for each
- Create a heat map (3x3 or 5x5)

---

## 6. REVISION STRATEGY & CHEAT SHEET

### 6.1 The One-Page Cheat Sheet

```
═══════════════════════════════════════════════════════
PROJECT PLANNING & EXECUTION — ONE-PAGE CHEAT SHEET
═══════════════════════════════════════════════════════

SCHEDULE PROCESS (6 STEPS)
  Plan → Define → Sequence → Estimate → Develop → Control

DEPENDENCIES (PDM)
  FS = Finish-to-Start (most common, ~90%)
  SS = Start-to-Start
  FF = Finish-to-Finish
  SF = Start-to-Finish (rare)

LEADS = OVERLAP (negative time)
LAGS  = WAIT     (positive time)

ESTIMATING TECHNIQUES
  Analogous   → past project (top-down, fast, less accurate)
  Parametric  → rate × quantity (statistical)
  Bottom-Up   → sum of activities (slow, accurate)
  Three-Point → PERT formula

PERT FORMULAS
  Expected Duration: PE = (O + 4M + P) / 6
  Standard Dev:      σ  = (P − O) / 6

CRITICAL PATH = longest path through network
  → activities on it have ZERO float
  → delay on critical = delay on project
  Float = LF − EF  (or  LS − ES)

SCHEDULE COMPRESSION
  Crashing      → add resources (↑ COST)
  Fast-Tracking → parallel work (↑ RISK)

EVM — THE CORE FORMULAS (memorize)
  PV = planned $ of work scheduled
  EV = planned $ of work DONE
  AC = actual $ spent
  BAC = total budget

  CV  = EV − AC   (>0 = under budget)
  SV  = EV − PV   (>0 = ahead of sched)
  CPI = EV / AC   (>1 = under budget)
  SPI = EV / PV   (>1 = ahead)

  EAC = BAC / CPI
  ETC = EAC − AC
  VAC = BAC − EAC

COST RESERVES
  Contingency Reserve → known risks  (in baseline, PM controls)
  Management Reserve  → unknown risks (above baseline, mgmt approves)

CONTRACT TYPES
  Fixed-Price (FP)    → seller carries risk; clear scope
  Cost-Reimbursable   → buyer carries risk; unclear scope
  Time & Materials    → hybrid; small/urgent jobs

PROCUREMENT DOCS
  RFI = info  | RFQ = quote  | RFP = proposal
  IFB = bid   | SOW = scope description

RISK MGMT (7 STEPS)
  Plan → Identify → Qualitative → Quantitative
       → Plan Responses → Implement → Monitor

RISK ANALYSIS
  Qualitative  = P × I (heat map) — do for ALL risks
  Quantitative = numerical (EMV, decision tree, Monte Carlo)
  EMV = Probability × Impact ($)

RISK RESPONSES
  Negative: Avoid · Transfer · Mitigate · Accept
  Positive: Exploit · Share · Enhance · Accept

QUALITY
  QA (process) — prevent defects — audits
  QC (product) — detect defects — inspections
  Quality = meets requirements
  Grade = category of features
  Cost of Quality:
    Conformance:    Prevention + Appraisal (good $)
    Non-Conformance: Internal + External Failure (bad $)

PDCA: Plan → Do → Check → Act

CHANGE CONTROL: All changes → Change Request →
  Evaluated → CCB Decision → Communicate → Implement

CLOSING
  Acceptance · Transition · Release · Contract close
  Post-mortem · Archive · Lessons learned
═══════════════════════════════════════════════════════
```

### 6.2 Memory Tricks

- **PERT formula:** "Optimist + 4 Most Likely + Pessimist, all over 6" — sing it.
- **EVM:** EV is always the hero. Subtract = variance. Divide = index.
- **CPI/SPI > 1 = good** ("Greater than 1, having fun")
- **Negative risk responses (ATMA):** "**A**lways **T**ry **M**y **A**gile-method"
- **Positive risk responses (ESEA):** "**E**very **S**uccess **E**arns **A**pplause"
- **Critical path:** **L**ongest path = **L**east flexibility
- **Crashing = Cash. Fast-tracking = Frantic.**
- **PDCA:** "**P**lease **D**on't **C**all **A**fter [hours]"
- **Procurement docs (RFI/RFQ/RFP):** "**I**nfo → **Q**uote → **P**roposal" (in order of complexity)

### 6.3 Daily Revision (Last 3 Days Before Exam)

- **Day -3:** Re-read cheat sheet + redo Module 1 & 2 quizzes
- **Day -2:** Re-read cheat sheet + redo Module 3 & 4 quizzes + practice 3 EVM problems
- **Day -1:** Re-read cheat sheet + take both mock tests below + review wrong answers

---

## 7. MOCK TESTS WITH ANSWERS & EXPLANATIONS

### MOCK TEST 1 — Schedule, Budget & Procurement (15 questions)

**1.** A task has O=6, M=10, P=20 days. PERT estimate?
   a) 10 days
   b) 11 days
   c) 12 days
   d) 14 days

**2.** Standard deviation for the same task?
   a) 1.67 days
   b) 2.33 days
   c) 4.0 days
   d) 14 days

**3.** The most common dependency type is:
   a) Start-to-Finish
   b) Start-to-Start
   c) Finish-to-Finish
   d) Finish-to-Start

**4.** A 5-day lag means the successor:
   a) Starts 5 days BEFORE predecessor finishes
   b) Starts 5 days AFTER predecessor finishes
   c) Finishes 5 days before
   d) Has 5 days of float

**5.** The critical path is the:
   a) Most expensive path
   b) Path with most resources
   c) Longest path through the network
   d) Path most likely to fail

**6.** Activities on the critical path have how much float?
   a) Maximum float
   b) Zero float
   c) Negative float
   d) Variable float

**7.** Adding more resources to compress the schedule is called:
   a) Fast-tracking
   b) Crashing
   c) Resource leveling
   d) Levering

**8.** Performing previously sequential activities in parallel is called:
   a) Crashing
   b) Fast-tracking
   c) Resource smoothing
   d) Re-baselining

**9.** EV = $40,000, AC = $50,000, PV = $45,000. CV is:
   a) +$5,000
   b) −$5,000
   c) −$10,000
   d) +$10,000

**10.** Using the same data, CPI is approximately:
   a) 0.80
   b) 0.89
   c) 1.00
   d) 1.13

**11.** A CPI of 1.15 indicates:
   a) Behind schedule
   b) Over budget
   c) Under budget
   d) Late delivery

**12.** Which contract puts most risk on the seller?
   a) Cost Plus Fixed Fee
   b) Cost Plus Award Fee
   c) Time & Materials
   d) Firm Fixed Price

**13.** A Statement of Work (SOW) is:
   a) The vendor's proposal
   b) A detailed description of what's to be delivered
   c) A budget summary
   d) The contract itself

**14.** Bottom-up estimating is most accurate when:
   a) The project is just starting
   b) Detailed scope is available
   c) You have no historical data
   d) Time is very limited

**15.** Sunk costs should:
   a) Be added to current estimates
   b) Drive go/no-go decisions
   c) Be ignored in future decisions
   d) Be reimbursed by the customer

#### Mock Test 1 — Answer Key

| # | Answer | Explanation |
|---|--------|-------------|
| 1 | b | (6 + 4(10) + 20)/6 = 66/6 = 11 |
| 2 | b | (20 − 6)/6 = 14/6 ≈ 2.33 |
| 3 | d | FS is the most common (~90% of dependencies) |
| 4 | b | Lag = wait. Successor starts AFTER. |
| 5 | c | Critical path = longest path through the diagram |
| 6 | b | Critical path activities have ZERO float by definition |
| 7 | b | Crashing = adding resources (costs more) |
| 8 | b | Fast-tracking = parallelizing (more risk) |
| 9 | c | CV = EV − AC = 40K − 50K = −10K (over budget) |
| 10 | a | CPI = EV/AC = 40/50 = 0.80 |
| 11 | c | CPI > 1 = under budget |
| 12 | d | Fixed-price → seller absorbs all overrun risk |
| 13 | b | SOW = scope description |
| 14 | b | Bottom-up needs detailed scope; most accurate |
| 15 | c | Sunk costs are irrelevant to future decisions |

---

### MOCK TEST 2 — Risk, Quality & Closure (15 questions)

**1.** A risk is:
   a) A current problem
   b) An uncertain future event
   c) A budget overrun
   d) A schedule delay

**2.** Risk score is calculated as:
   a) Probability + Impact
   b) Probability − Impact
   c) Probability × Impact
   d) Probability / Impact

**3.** Buying insurance to handle a risk is which response?
   a) Avoid
   b) Mitigate
   c) Transfer
   d) Accept

**4.** Adding a redundant server to reduce failure impact is:
   a) Avoid
   b) Mitigate
   c) Transfer
   d) Exploit

**5.** "We'll deal with it if it happens, no plan made" is:
   a) Active acceptance
   b) Passive acceptance
   c) Transfer
   d) Mitigate

**6.** Which is a positive risk response?
   a) Mitigate
   b) Avoid
   c) Exploit
   d) Transfer

**7.** A risk has 25% probability and $40,000 impact. EMV?
   a) $1,000
   b) $10,000
   c) $25,000
   d) $40,000

**8.** Quality Assurance focuses on:
   a) Testing the product
   b) The process used to build the product
   c) Customer satisfaction surveys
   d) Defect counts

**9.** Quality Control focuses on:
   a) Process improvements
   b) Audits and training
   c) The product/deliverable
   d) Strategic planning

**10.** PDCA stands for:
   a) Plan, Develop, Check, Action
   b) Plan, Do, Check, Act
   c) Prepare, Document, Control, Audit
   d) Prevent, Deliver, Check, Adjust

**11.** Pareto's principle suggests:
   a) Quality costs the same regardless of effort
   b) 80% of defects come from 20% of causes
   c) All risks are equal
   d) Fast-tracking saves 20% time

**12.** Cost of Conformance includes:
   a) Rework and scrap
   b) Warranty claims
   c) Prevention and appraisal
   d) Customer compensation

**13.** All scope changes must:
   a) Be approved by the team
   b) Go through integrated change control
   c) Be implemented immediately
   d) Increase the budget

**14.** A Risk Register should include:
   a) Only the top 3 risks
   b) Description, P×I, owner, response, trigger, status
   c) Only mitigation plans
   d) Just probability scores

**15.** The primary purpose of a project post-mortem is to:
   a) Assign blame for failures
   b) Capture lessons learned for future projects
   c) Calculate final costs only
   d) Produce executive reports

#### Mock Test 2 — Answer Key

| # | Answer | Explanation |
|---|--------|-------------|
| 1 | b | A risk is an UNCERTAIN future event. Problems already happened. |
| 2 | c | Risk score = P × I |
| 3 | c | Insurance = transferring financial risk to a third party |
| 4 | b | Reducing impact through redundancy = Mitigation |
| 5 | b | No plan, just monitor = Passive acceptance |
| 6 | c | Exploit (along with Share, Enhance, Accept) is for positive risks |
| 7 | b | EMV = 0.25 × 40,000 = $10,000 |
| 8 | b | QA = process focused (prevent defects) |
| 9 | c | QC = product focused (detect defects) |
| 10 | b | Plan, Do, Check, Act |
| 11 | b | Pareto = 80/20 principle |
| 12 | c | Conformance = Prevention + Appraisal (good investment) |
| 13 | b | All changes flow through integrated change control |
| 14 | b | Full risk register includes all those fields |
| 15 | b | Post-mortem captures lessons learned (NOT for blame) |

> **Scoring guide:** 13–15 correct = exam-ready. 10–12 = re-read weak modules. <10 = restart Section 3.

---

## 8. TIME MANAGEMENT PLANS

### 7-Day Plan (Crash Course — ~4 hrs/day)

| Day | Tasks |
|-----|-------|
| 1 | All Module 1 videos + estimating readings + PERT practice |
| 2 | Network diagrams + critical path + Take Quizzes 1 & 2 + Submit Schedule peer review |
| 3 | Module 2 videos + EVM deep dive (memorize formulas) |
| 4 | Procurement + contracts + Take Quizzes 3 & 4 + Submit Cost peer review |
| 5 | Module 3 videos + readings + Take Quizzes 5 & 6 + Submit Risk Register peer review |
| 6 | Module 4 videos + readings + Take Quizzes 7 & 8 + Submit Post-Mortem peer review |
| 7 | Cheat sheet + both mock tests + retake any failed quiz |

### 15-Day Plan (Recommended Pace — ~2 hrs/day)
Compress the 21-day plan in Section 2 to 15 days by combining content days and finishing all peer reviews by Day 13. Reserve Days 14–15 for mock tests and revision.

### 30-Day Plan (Deep Mastery — ~1 hr/day)

- **Week 1:** Module 1 — one topic per day; practice 5 PERT problems; build 2 network diagrams
- **Week 2:** Module 2 — one topic per day; work through 5 EVM scenarios with full formulas
- **Week 3:** Module 3 — one topic per day; build a real Risk Register for a personal project
- **Week 4:** Module 4 + revision; both mock tests; cheat-sheet drilling; submit any remaining peer reviews

---

## 9. CONFIDENCE BOOSTER TIPS

1. **EVM is the hardest topic — front-load it.** Spend extra time. Once you can compute CV, SV, CPI, SPI, EAC, ETC in your sleep, half the exam is yours.
2. **Write out the EVM and PERT formulas every morning** for 3 days before the exam. Muscle memory beats memorization.
3. **Watch every video at 1.25× speed first**, then re-watch tricky sections at normal speed. Saves hours.
4. **Treat the 90-minute Earned Value reading as a mini-textbook.** Read it twice. It's the densest content in the course.
5. **For each peer-review submission, give thoughtful reviews to others first.** The rubric becomes obvious and your own work improves.
6. **Use real projects from your life to practice.** Plan a vacation as a project — build the schedule, estimate costs, identify risks, define quality criteria. Concepts stick when applied.
7. **The PMBOK Guide isn't required, but skimming the PMI Process Groups chart is gold.** It maps cleanly to this entire course.
8. **Don't binge.** Two focused hours beats six exhausted ones. EVM math especially needs a fresh brain.
9. **If a quiz score is borderline, re-read the section before retaking — don't keep guessing.**
10. **Trust the framework.** This course teaches the same vocabulary used by PMP-certified PMs worldwide. Learning it once pays career dividends.

---

## 10. FINAL GOAL CHECKLIST

Before your final attempt, you should be able to (without looking):

- [ ] Recite the PERT formula and standard deviation formula
- [ ] Compute PE for any 3-point estimate in under 30 seconds
- [ ] Find the critical path on a 5–7 activity diagram
- [ ] Calculate float for any non-critical activity
- [ ] Distinguish FS, SS, FF, SF dependencies
- [ ] Distinguish leads and lags with examples
- [ ] Distinguish crashing vs fast-tracking
- [ ] Recite all 8 EVM formulas (PV, EV, AC, CV, SV, CPI, SPI, EAC)
- [ ] Compute EVM metrics for a sample scenario
- [ ] List the 5 cost types (Direct, Indirect, Fixed, Variable, Sunk)
- [ ] Distinguish contingency vs management reserve
- [ ] Match contract types to scope clarity (FP / Cost+ / T&M)
- [ ] Recite the 7-step risk management process
- [ ] List the 4 negative risk responses + 4 positive responses
- [ ] Compute EMV
- [ ] Distinguish QA vs QC with examples
- [ ] Define Cost of Quality (Conformance + Non-Conformance)
- [ ] Recite PDCA
- [ ] Describe the integrated change control flow
- [ ] List the steps in closing a project
- [ ] Score 13+/15 on both mock tests

If every box is checked, **you'll pass with strong understanding — not just memorization.** That's the real goal.

---

*Good luck. This course is more technical than the Agile course — formulas matter. Master EVM and PERT, drill the cheat sheet, and trust the process. The same instructor (Christy Bozic) leads all three courses in the specialization, so your learning compounds.*
