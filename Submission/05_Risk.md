# Assignment 5 – Risk Management Plan & Risk Register

**Project Title:** Smart Building Automation for Chaac University   **Course:** IT Project Management  
**Team:** Group 8 (Kaushal Kudale, Clayton Stephenson)  
**Date:** November 2026  
**Document Status:** Baseline Generated Through Step 2 (Prepared for Step 3 Human-in-the-Loop Review)

## Table of Contents

1. Executive Summary
2. Step 1: Project Data Compilation & AI Grounding Baseline
   - 2.1 Project Charter & Strategic Alignment
   - 2.2 Project Scope Baseline
   - 2.3 Schedule Network & Critical Path Baseline
   - 2.4 Budget, Cost Constraints & Authority Limits
   - 2.5 Stakeholder Matrix & Organizational Landscape
   - 2.6 Human Resource Allocation & Prior HR Risk Baseline
   - 2.7 AI Tool Ingestion & Prompt Grounding Architecture
3. Step 2: Risk Prioritization Framework & Top 15 Project Risk Register
   - 3.1 Risk Prioritization Framework & Evaluation Criteria
     - 3.1.1 Likelihood (Probability) Scale
     - 3.1.2 Impact (Severity) Multi-Dimensional Thresholds
     - 3.1.3 Probability-Impact Scoring Matrix (3 ×3)
     - 3.1.4 Priority Level Definitions & Action Thresholds
   - 3.2 Top 15 Project Risk Register (Summary Matrix)
   - 3.3 Comprehensive Risk Profiles (Detailed Breakdown of Risks 1–15)
     - RISK-01: Legacy BMS & HVAC Proprietary Protocol Incompatibility
     - RISK-02: Critical Path Project Governance & PM Single Point of Failure (SPOF)
     - RISK-03: Campus-Wide IoT Sensor Cyber Vulnerability & Network Infiltration
     - RISK-04: Academic Term Disruption During Live Cutover & HVAC Commissioning
     - RISK-05: Critical-Path IoT Hardware Supply Chain Lead-Time Delays
     - RISK-06: Machine Learning Energy Optimization Algorithm Underperformance
     - RISK-07: Building Occupant Behavioral Resistance & Physical Sensor Tampering
     - RISK-08: Municipal Building Code Permitting & Regulatory Inspection Holds
     - RISK-09: Concurrent Critical Path Resource Overlap During Live Testing (Tasks Z & AA)
     - RISK-10: RF Signal Attenuation & Wireless Dead Zones in Historic Masonry Buildings
     - RISK-11: Predictive Maintenance False-Alarm Saturation & Operator Distrust
     - RISK-12: Facilities Management Staff Digital Transformation Resistance & Training Gaps
     - RISK-13: Vendor Contract Disputes, Scope Ambiguity & Uncontrolled Change Orders
     - RISK-14: Pre-Project Training Dependency & Partial Skill Matches
     - RISK-15: Post-Project Technical Documentation Deficiencies & Vendor Handoff Gaps
4. Next Steps: Preparation for Step 3 (Human-in-the-Loop Review) & Step 4 (Submission)

---

## 1. Executive Summary

This deliverable fulfills **Step 1** and **Step 2** of **Assignment 5 – Risk** for the Chaac University Smart Building Automation project.

In **Step 1**, our team gathered, synthesized, and structured all foundational project baselines developed throughout Assignments 1 through 4—including the Project Charter, Scope Statement, WBS Dictionary, Network Diagram (Critical Path analysis), Stakeholder Register, and HR Resource Allocation / SPOF analysis. This multi-layered corpus was formatted and provided to an advanced AI architecture using a formal PMBOK-aligned system prompt.

In **Step 2**, the AI system identified and prioritized the **Top 15 Project Risks** threatening schedule, cost, technical performance, campus operations, and regulatory compliance. Each risk profile provides:

1. **Priority Rating (High / Medium / Low):** Explicitly mapped to an objective 3 ×3 Risk Matrix based on defined quantitative and qualitative probability and impact thresholds.
2. **Mitigation Strategies:** Multi-phase, actionable countermeasures designed to systematically reduce either risk probability or severity prior to materialization.
3. **Additional Relevant Information:** Comprehensive operational context including designated **Risk Owners** (mapped to named project roles and personnel), specific **Early Warning Signs / Triggers**, robust **Contingency Plans**, and residual risk considerations.

This document serves as the unedited, rigorous AI-generated risk baseline ready for human-in-the-loop critical review, redlining, and track-changes refinement in **Step 3**.

---

## 2. Step 1: Project Data Compilation & AI Grounding Baseline

To ensure the AI risk identification process was deeply anchored in our specific project reality rather than generating generic IT platitudes, our team compiled all verified data from prior project lifecycle phases into a unified grounding context.

### Section 2: Project Data Compilation Flow

| Phase / Source | Deliverable | Key Baseline Data Fed to AI Engine |
| :--- | :--- | :--- |
| **Assignment 1** | Project Charter & Initiation | Budget: $3.2M \| Timeline: 18 Months \| Business Case: $2M Energy Spend \| Sponsor: John Doe |
| **Assignment 2** | Project Scope Baseline & Stakeholder Matrix | 35 Buildings \| 5,000+ IoT Sensors \| Out of Scope: Dorms & Structural \| 9 Stakeholder Groups |
| **Assignment 3** | WBS Decomposition & Critical Path Schedule | 40 Activities (A–AN) \| 390 Business Days \| 16 Critical Path Tasks \| 2 Days Float |
| **Assignment 4** | Human Resource Allocation & Capacity Plan | 24 Assigned Staff \| 4 Full Matches \| 36 Partial Matches \| 4 Resource SPOF Risks (01–04) |
| **Step 1** | AI Grounding Repository | Compiled multi-source baseline fed to AI engine via structured PMBOK prompt |
| **Step 2** | Generated Output | Top 15 Project Risks with Priority Ratings, Mitigations, Owners, Triggers & Contingencies |

### 2.1 Project Charter & Strategic Alignment

- **Project Title:** Smart Building Automation for Chaac University.
- **Campus Profile:** 35 university buildings, 50+ facilities management staff.
- **Business Justification:** Chaac University spends approximately $2,000,000 annually on energy. Legacy campus building management and HVAC controls are outdated, fragmented, and run on disparate manufacturer protocols. Institutional sustainability goals mandate a major reduction in greenhouse gas emissions.
- **Key SMART Objectives:**
  1. Achieve a **30% reduction in campus energy consumption** within 12 months post-commissioning (target measurement date: March 30, 2029).
  2. Achieve a **50% reduction in maintenance response time** within 6 months after  commissioning (by September 30, 2028).
  3. Maintain ≥ **95% system uptime and telemetry reliability** across all 35 buildings.
  4. Reduce campus carbon footprint by **25%**, validated by sustainability  reports.
- **Target Project Timeline:** September 30, 2026 to March 30, 2028 (18 calendar months / 78 working weeks / 390 business days).

### 2.2 Project Scope Baseline

- **In-Scope Work Packages:**
  - Procurement, staging, field mounting, and network provisioning of **5,000+ IoT environmental and power sensors** (temperature, occupancy, humidity, airflow, electrical sub-metering).
  - Configuration and deployment of **smart control systems** (digital thermostats, VAV controllers, lighting relays).
  - Direct bidirectional **software and hardware integration** with legacy Building Management Systems (BMS) and fragmented Heating, Ventilation, and Air Conditioning (HVAC) chillers/boilers across 35 buildings.
  - Development and deployment of an AI-driven **Predictive Maintenance Platform** to analyze equipment wear and detect anomalous vibration/temperature signatures.
  - Engineering and live tuning of proprietary **Machine Learning Energy Monitoring & Optimization Algorithms** to dynamically modulate setpoints based on occupancy and weather forecasts.
  - UI/UX design, cloud deployment, and system integration of a **Centralized Management Dashboard** and Facilities Mobile Application.
  - Development and deployment of a gamified **Student Sustainability Engagement Mobile App** to promote green campus habits.
  - Delivery of professional **technical training programs for 50+ university facility management staff**.
  - Final delivery of operational documentation: System Maintenance Guide, Troubleshooting Playbooks, Energy Efficiency & Cost Savings Baseline Report, and Sustainability Impact Roadmap.
- **Explicitly Out-of-Scope:**
  - Major structural renovations, architectural alterations, or wall demolition in campus buildings.
  - Non-automation mechanical replacements (e.g., full chiller replacements, ductwork rebuilds, landscaping, furniture).
  - Student residence halls / dormitories (strictly deferred to a separate Phase 2 capital initiative).

### 2.3 Schedule Network & Critical Path Baseline

- **Schedule Model:** 40 discrete WBS Level 4 work packages (labeled **Activity A through Activity AN**).
- **Project Duration:** 390 business days (78 weeks) within an allowable window of 392 business days, leaving **exactly 2 business days of total project float**.
- **Critical Path Composition (16 Activities with Total Float = 0 Days):**

Critical Path=A→B→C→D→I→N→R→U→V→Z→AA→AD→AJ→AK→AM→AN

- Activity A: Obtain Project Charter sign-off (3 days)
- Activity B: Finalize stakeholder register; hold kickoff meeting (7 days)
- Activity C: Develop project management plan (20 days)
- Activity D: Select vendors and contract with SLAs (40 days)
- Activity I: Assess HVAC compatibility and design integration (30 days)
- Activity N: Define requirements and design smart control configuration (25 days)
- Activity R: Procure and deliver smart control devices (40 days)
- Activity U: Install and test smart controls in 35 buildings (79 days)
- Activity V: Integrate, commission, and audit BMS in 35 buildings (70 days)
- Activity Z: Test predictive maintenance on live data; accept alerts (20 days)
- Activity AA: Tune algorithms on live sensor data (20 days)
- Activity AD: Integrate dashboard data; complete security testing and UAT (45 days)
- Activity AJ: Develop training materials (15 days)
- Activity AK: Train staff and assess competency (21 days)
- Activity AM: Verify deliverables and hand over system (8 days)
- Activity AN: Obtain acceptance; close contracts; capture lessons learned (11 days)
- **Schedule Vulnerability:** Any delay exceeding 2 business days on any of these 16 critical activities immediately pushes project completion beyond the mandatory March 30, 2028 contract deadline.

### 2.4 Budget, Cost Constraints & Authority Limits

- **Total Pre-Approved Capital Budget:** $3,200,000 USD.
- **Project Manager Spending Authority Limit:** $3,000,000 USD.
- **Management Reserve / Contingency Buffer:** $200,000 USD (the $200,000 gap between the PM’s $3,000,000 spending authority and the $3,200,000 budget. Spending above $3,000,000 goes to Project Sponsor John Doe)
- **Financial Exposure Rule:** Any unmitigated technical rework or subcontractor dispute exceeding $200,000 immediately creates an unbudgeted overrun.

### 2.5 Stakeholder Matrix & Organizational Landscape

- **John Doe (Project Sponsor & University Executive Leadership):** High influence, high interest. Under severe pressure from the Board of Trustees to cut the $2M energy bill; zero tolerance for budget surprises; requires concise financial reporting.
- **Jane Smith (Project Manager / PMO; Casey W. Morgan in the assignment 4 staffing plan): Very high influence, very high interest.**
- **Facilities Director (Campus Facilities Management):** High influence, high interest. 20-year campus veteran; highly protective of his staff; skeptical of complex automated IT solutions that could disrupt physical plant reliability.
- **Sustainability Director (Office of Sustainability):** Medium influence, high interest. Dedicated champion of the 25% carbon reduction target; primary liaison for the student app.
- **IT Director (University IT & Enterprise Networking):** High influence, high interest. Risk-averse; extremely concerned regarding cybersecurity threats, IP address depletion, and data vulnerabilities created by connecting 5,000+ IoT nodes to the campus backbone.
- **Building Occupants (Faculty, Deans, Administrative Staff, Students):** Medium influence, medium interest. Highly sensitive to classroom disruptions, noise, and indoor temperature swings; high likelihood of pushback if automation causes discomfort.
- **External Vendors / Subcontractors (IoT hardware, BMS integrators, software developers):** High influence, high interest. Profit-motivated; sensitive to ambiguous technical specifications; potential source of scope creep and delay.
- **Regulatory & Compliance Authorities (Municipal building inspectors, fire marshals, energy code officials):** High influence, low interest. Can issue stop-work orders for non-compliant electrical or life-safety modifications; long bureaucratic lead times.

### 2.6 Human Resource Allocation & Prior HR Risk Baseline

- **Roster Baseline:** 29 eligible personnel evaluated; 24 assigned to 40 tasks; 5 floating/unassigned candidates available.
- **Skill Match Distribution:** 4 Full Matches (Activities C, K, L, AA) and 36 Partial Matches requiring mandatory pre-project training (up to 12 weeks per person prior to Day 1).
- **Previously Documented Resource Single Points of Failure (SPOF) (from Assignment 4):**
  - **RISK-01:** Casey W. Morgan assigned to 6 critical path tasks (A, B, C, D, AM, AN), creating severe leadership single-point failure risk.
  - **RISK-02:** Robin T. Alvarez assigned to critical path Task I (HVAC compatibility) while sole backup Taylor B. Adams is 100% loaded on Task H.
  - **RISK-03:** Quinn M. Lewis assigned to critical path Task R (hardware procurement) while backup Riley S. Harper is 100% loaded on Task Q.
  - **RISK-04:** Alexandra M. Reed (Task Z) and Taylor R. Jennings (Task AA) work concurrently on the critical path (Days 271–290) while designated as each other's sole backup.

### 2.7 AI Tool Ingestion & Prompt Grounding Architecture

To execute Step 1, all above data baselines were structured into an automated context package and processed by the AI engine under the following standardized prompt architecture:

```text
[SYSTEM PROMPT FOR AI RISK ENGINE]
Role: Senior Certified PMP Risk Manager & Lead Enterprise IoT Systems Architect.
Task: Evaluate the multi-source project baseline for the Chaac University Smart Building Automation
       project (Charters, WBS Level 4, PDM Network Diagram, Stakeholder Register, HR Allocation Plan).
Objective: Execute Step 2 by identifying the Top 15 critical project risks across all operational,
            technical, environmental, organizational, and contractual domains.
Output Requirements:
1. Define a clear, objective 3x3 Risk Prioritization Framework (High, Medium, Low) with explicit
    Likelihood and Impact criteria across Cost, Schedule, Scope, Safety, and Adoption dimensions.
2. Formulate a comprehensive Risk Register containing exactly 15 detailed risks.
3. For every risk, provide:
   - Unique Risk ID, Title, WBS Reference, and Category
   - Root Cause and Failure Scenario
   - Priority Rating (High, Medium, Low) with explicit Likelihood and Impact scores
   - Proactive Mitigation Strategies (Pre-event prevention)
   - Risk Owner (Assigned named role from project roster)
   - Early Warning Signs / Detection Triggers
   - Reactive Contingency Plans (Post-event containment)
   - Secondary / Residual Risk Considerations
```

---

## 3. Step 2: Risk Prioritization Framework & Top 15 Project Risk Register

### 3.1 Risk Prioritization Framework & Evaluation Criteria

To avoid subjective assessments, our team established an objective, quantitative and qualitative evaluation framework conforming to standard PMBOK (Project Management Body of Knowledge) and ISO 31000 risk assessment methodologies.

#### 3.1.1 Likelihood (Probability) Scale

The likelihood of a risk event materializing during the 18-month execution lifecycle is classified into three discrete levels:

| Level | Rating | Probability Range | Operational Definition & Criteria |
| :--- | :--- | :--- | :--- |
| **1** | **Low** | < 20 | Highly unlikely to occur; standard operating conditions apply; robust proven industry precedent; mature technology with minimal historical variance. |
| **2** | **Medium** | 20 | Moderate probability of occurrence; known industry challenge; involves complex legacy interfaces, multi-vendor coordination, or unvalidated user behaviors. |
| **3** | **High** | > 50 | Highly likely or near-certain to occur without aggressive intervention; demonstrated historical occurrence on campus; technical incompatibility or single points of human failure. |

#### 3.1.2 Impact (Severity) Multi-Dimensional Thresholds

Impact measures the potential adverse consequences of a risk event across five vital project constraints: Schedule (Critical Path), Budget (Cost), Technical Scope/Quality, Campus Operations/Safety, and Stakeholder Adoption.

| Impact Dimension | Level 1: Low (Minor) | Level 2: Medium (Moderate) | Level 3: High (Critical / Severe) |
| :--- | :--- | :--- | :--- |
| **Schedule (Critical Path)** | Slippage < 2 days; fully absorbed by internal float; zero impact on March 30, 2028 completion date. | Slippage of 3 − 10 business days; consumes project float; threatens downstream milestones but recoverable. | Slippage > 10 business days on Critical Path; directly breaches contract completion deadline (Day 390). |
| **Budget & Cost** | Financial variance 25,000 absorbed within PM discretionary operating allowance. | Financial variance of $25,000 – 100,000 partially consumes PM reserve; requires re-budgeting. | Financial variance $100,000 or breaching $200,000 Management Reserve; requires Board escalation. |
| **Technical Scope & Quality** | Minor non-critical software cosmetic defects; negligible impact on telemetry data. | Degraded performance in localized areas (e.g., 2–3 buildings); predictive maintenance accuracy delayed. | Core architectural failure; sensor data corrupted; inability to interface with HVAC/BMS across 35 buildings. |
| **Performance Target (Energy)** | Energy reduction target slip < 2 (achieves 28 savings). | Energy reduction target slip of  (achieves  savings); sponsor review required. | Energy reduction fails significantly (< 22 savings); fails core business justification and sponsor mandate. |
| **Campus Operations & Safety** | Zero disruption to classes; localized installer presence noticed by staff. | Minor classroom or office disruption; temporary HVAC shutoff scheduled outside peak hours. | Unplanned campus-wide HVAC failure during academic term; freeze damage; code violation or cyber breach. |

#### 3.1.3 Probability-Impact Scoring Matrix (3x3)3 ×3

Risk Severity Score is calculated as:

Risk Score=Likelihood (1--3)×Impact (1--3)

| Likelihood / Probability | Impact 1 (Low / Minor) | Impact 2 (Medium / Moderate) | Impact 3 (High / Severe) |
| :--- | :--- | :--- | :--- |
| **Level 3: High** (P > 50%) | **Score 3**<br>MEDIUM | **Score 6**<br>HIGH | **Score 9**<br>HIGH |
| **Level 2: Medium** (20% ≤ P ≤ 50%) | **Score 2**<br>LOW | **Score 4**<br>MEDIUM | **Score 6**<br>HIGH |
| **Level 1: Low** (P < 20%) | **Score 1**<br>LOW | **Score 2**<br>LOW | **Score 3**<br>MEDIUM |

#### 3.1.4 Priority Level Definitions & Action Thresholds

- **HIGH Priority (Risk Score 6 to 9):**
  - *Threshold Definition:* Catastrophic or critical threats to the project’s critical path schedule, budget reserves, campus physical safety, enterprise cybersecurity, or core business objectives (30% energy reduction).
  - *Management Action Mandate:* Immediate, proactive mitigation plan required prior to task commencement. Weeklyreview by Project Sponsor John Doe and PM Casey W. Morgan. Mandatory pre-allocated contingency budget and redundant staffing.
- **MEDIUM Priority (Risk Score 3 to 4):**
  - *Threshold Definition:* Material threats capable of causing noticeable schedule delays (consuming float), cost increases within PM spending authority ($25k–$100k), localized building commissioning frictions, or vendor performance disputes.
  - *Management Action Mandate:* Assigned risk owner must implement active mitigation and configure leading indicators (triggers). Monitored bi-weekly during standard PMO status reviews.
- **LOW Priority (Risk Score 1 to 2):**
  - *Threshold Definition:* Minor operational variances, negligible technical bugs, or minor administrative delays easily absorbed by existing task float and standard management discretion.
  - *Management Action Mandate:* Logged in project risk register; reviewed monthly; managed via standard operational change control without requiring executive intervention.

### 3.2 Top 15 Project Risk Register (Summary Matrix)

The table below summarizes the Top 15 Project Risks identified through AI analysis of the Chaac University Smart Building Automation baseline, ordered by Priority Level and Risk Score.

| Risk ID | Risk Name / Title | Category | Primary WBS | P | I | Score | Priority | Designated Risk Owner |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RISK-01** | Legacy BMS & HVAC Proprietary Protocol Incompatibility | Technical / Integration | 1.2.1, 1.2.2 | 3 | 3 | **9** | **HIGH** | Robin T. Alvarez / Taylor B. Adams |
| **RISK-02** | Critical Path Project Governance & PM Single Point of Failure | Resource / Governance | 1.6.1, 1.6.2, 1.6.4 | 3 | 3 | **9** | **HIGH** | John Doe / Cameron A. Fox |
| **RISK-03** | Campus-Wide IoT Sensor Cyber Vulnerability & Network Breach | Cybersecurity / IT | 1.1.1, 1.4.1 | 2 | 3 | **6** | **HIGH** | Alex J. Thompson / IT Director |
| **RISK-04** | Academic Disruption During Live Cutover & HVAC Commissioning | Operational / Facilities | 1.2.1.3, 1.2.2.3 | 2 | 3 | **6** | **HIGH** | Robin T. Alvarez / Facilities Dir. |
| **RISK-05** | Critical-Path IoT Hardware Supply Chain Lead-Time Delays | Procurement / Supply | 1.1.2.2 (Task R) | 2 | 3 | **6** | **HIGH** | Quinn M. Lewis / Riley S. Harper |
| **RISK-06** | Machine Learning Energy Optimization Underperformance | Technical / Performance | 1.3.2, 1.5.2 | 2 | 3 | **6** | **HIGH** | Taylor R. Jennings / Sustainability Dir. |
| **RISK-07** | Building Occupant Discomfort Resistance & Sensor Tampering | Stakeholder / Cultural | 1.1.1.3, 1.4.1 | 3 | 2 | **6** | **HIGH** | Facilities Director / Cameron A. Fox |
| **RISK-08** | Municipal Building Code Permitting & Regulatory Holds | Regulatory / Legal | 1.6.2.3, 1.6.3.3 | 2 | 3 | **6** | **HIGH** | Reese T. Walker / Dakota L. Hayes |
| **RISK-09** | Concurrent Critical Path Resource Overlap (Tasks Z & AA) | Resource / Critical Path | 1.3.1.2, 1.3.2.2 | 2 | 2 | **4** | **MEDIUM** | Jamie K. Nguyen / Alexandra M. Reed |
| **RISK-10** | RF Signal Attenuation in Historic Masonry Buildings | Technical / Infrastructure | 1.1.1.1, 1.1.1.3 | 2 | 2 | **4** | **MEDIUM** | Jesse F. Morales / Parker E. Simmons |
| **RISK-11** | Predictive Maintenance False-Alarm Saturation & Distrust | Operational / Adoption | 1.3.1.1, 1.3.1.2 | 2 | 2 | **4** | **MEDIUM** | Jamie K. Nguyen / Alexandra M. Reed |
| **RISK-12** | Facilities Staff Resistance to Digital Transformation | Organizational / Change | 1.5.1 (Tasks AJ, AK) | 2 | 3 | **6** | **HIGH** | Riley S. Harper / Facilities Dir. |
| **RISK-13** | Vendor Contract Disputes, Scope Ambiguity & Change Orders | Contractual / Financial | 1.6.2.2 (Task D) | 2 | 2 | **4** | **MEDIUM** | Casey W. Morgan (PM) |
| **RISK-14** | Student Engagement Mobile App Low Adoption & Disinterest | Deliverable / Social | 1.4.2 (Tasks M, S) | 2 | 1 | **2** | **LOW** | Jordan F. Blake / Skylar P. Bennett |
| **RISK-15** | Post-Project Documentation Deficiencies & Handoff Gaps | Operational / Handoff | 1.5.3, 1.6.4 | 1 | 2 | **2** | **LOW** | Morgan J. Lee / Facilities Dir. |

### 3.3 Comprehensive Risk Profiles (Detailed Breakdown of Risks 1–15)

#### RISK-01: Legacy BMS & HVAC Proprietary Protocol Incompatibility

- **Risk ID:** RISK-01
- **WBS Reference:** 1.2.1.1 (Task H), 1.2.2.1 (Task I), 1.2.1.3 (Task V), 1.2.2.3 (Task W)
- **Risk Category:** Technical / Systems Integration (Critical Path)
- **Priority Rating:** **HIGH** (Likelihood: 3 [High] × Impact: 3 [Severe] = **Score: 9**)
- **Root Cause & Failure Scenario:** Chaac University's 35 campus buildings have been constructed and renovated across multiple decades, resulting in a fragmented patchwork of legacy pneumatic controls, proprietary HVAC controllers (e.g., legacy Johnson Controls, Honeywell, Siemens), and obsolete Building Management Systems (BMS). During critical path Task I (HVAC Compatibility Assessment) and Task V (BMS Commissioning), engineers may discover that older field controllers lack documented APIs, open BACnet/IP, or Modbus capabilities. Attempting to force digital commands onto these legacy units could result in communication failure, corrupted telemetry, or complete inability to automate thermal controls.
- **Mitigation Strategies:**
  1. *Early Protocol Discovery Audits:* Prior to completing vendor contracts (Task D), execute mandatory on-site physical controller hardware and firmware audits across all 35 buildings to catalogue exact chipset versions.
  2. *Universal Gateway Hardware Specification:* Mandate that integration contracts require multi-protocol hardware edge gateways (e.g., Tridium Niagara Framework) capable of translating legacy proprietary bus signals (e.g., BACnet MS/TP, LonWorks, Modbus RTU) into open standard REST/MQTT protocols.
  3. *Vendor Warranty & Interface SLAs:* Enforce contract clauses requiring original equipment manufacturers (OEMs) or certified third-party gateway providers to provide certified driver integration within a guaranteed 10-day turnaround SLA.
- **Risk Owner:** Robin T. Alvarez (HVAC Lead) & Taylor B. Adams (BMS Systems Architect).
- **Early Warning Signs / Triggers:**
  - Incomplete or missing technical wiring diagrams discovered during preliminary surveys (Task G / H).
  - Controller firmware revision dates older than 15 years with discontinued manufacturer support.
  - Excessive packet latency (> 2,000 ms) or communication dropouts during preliminary Task H/I bench testing.
- **Contingency Plans:**
  - *Isolated Digital Thermostat Bypass:* If a legacy chiller/boiler controller cannot accept direct digital inputs, install non-invasive external smart pneumatic transducers or digital auxiliary dry-contact relays to control setpoints at the sub-panel level without modifying core controller firmware.
  - *Emergency Subcontractor Engagement:* Deploy pre-negotiated Master Services Agreement (MSA) specialty firmware reverse-engineers, funded from the $200,000 Management Reserve.

#### RISK-02: Critical Path Project Governance & PM Single Point of Failure (SPOF)

- **Risk ID:** RISK-02 (Reflects HR SPOF-01 from Assignment 4)
- **WBS Reference:** 1.6.1.1 (Task A), 1.6.1.2 (Task B), 1.6.2.1 (Task C), 1.6.2.2 (Task D), 1.6.4.1 (Task AM), 1.6.4.2 (Task AN)
- **Risk Category:** Human Resources / Schedule Governance (Critical Path)
- **Priority Rating:** **HIGH** (Likelihood: 3 [High] × Impact: 3 [Severe] = **Score: 9**)
- **Root Cause & Failure Scenario:** In the human resource allocation baseline (Assignment 4), Project Manager Casey W. Morgan is assigned to 6 distinct Critical Path activities (A, B, C, D, AM, AN), representing 712 project hours. This violates Single Point of Failure Test 2 (≥3 critical tasks). If Casey experiences unexpected acute illness, personal emergency, burnout, or resignation during early critical vendor contracting (Days 31–70) or final handover (Days 372–390), all formal decision-making, executive escalation to Sponsor John Doe, and contractual authorizations halt, creating an unrecoverable critical path schedule slippage.
- **Mitigation Strategies:**
  1. *Executive Co-Lead & Deputy PM Structure:* Formally appoint Cameron A. Fox as Deputy Project Manager and Skylar P. Bennett as PM Support. Require Cameron to attend all governance meetings, vendor negotiations, and project reviews.
  2. *Standardized Project Management Information System (PMIS):* Mandate that all procurement logs, contract negotiations, stakeholder sign-offs, and risk registers are maintained daily in a cloud PMIS repository with transparent access rather than on personal drives.
  3. *Mandatory Pre-Project Governance Training:* Require Cameron A. Fox to complete the 10-week pre-project Project Controls & Governance Workshop before Day 1 to ensure instant takeover capability.
- **Risk Owner:** John Doe (Project Sponsor) & Cameron A. Fox (Deputy)
- **Early Warning Signs / Triggers:**
  - Project Manager logging > 45 hours/week during contracting phases.
  - Delayed executive meeting minutes or missed weekly stakeholder reporting windows.
  - Slow sign-offs on vendor RFPs during Task D (Days 31–70).
- **Contingency Plans:**
  - *Instant Governance Delegation:* Sponsor John Doe immediately executes written delegation of PM spending authority (up to $3,000,000) to Cameron A. Fox.
  - *Mobilize Floating Roster Personnel:* Reassign unassigned senior candidate Avery K. Martin or Drew C. Scott from the project roster to assume Cameron's secondary tasks (Tasks F, X, AL) so Cameron can devote 100% full-time effort to managing the Critical Path.

#### RISK-03: Campus-Wide IoT Sensor Cyber Vulnerability & Network Infiltration

- **Risk ID:** RISK-03
- **WBS Reference:** 1.1.1.3 (Task T), 1.1.2.3 (Task U), 1.4.1.2 (Task AD)
- **Risk Category:** Cybersecurity & Campus IT Infrastructure
- **Priority Rating:** **HIGH** (Likelihood: 2 [Medium] × Impact: 3 [Severe] = **Score: 6**)
- **Root Cause & Failure Scenario:** The project introduces 5,000+ IoT sensors, microcontrollers, and smart controls into Chaac University's physical facilities. The IT Director specifically noted severe apprehension regarding enterprise cyber threats. Many commodity IoT sensors utilize hardcoded default credentials, unencrypted MQTT communication, or insecure bootloader firmware. Malicious threat actors could compromise edge sensors to pivot onto the university's core administrative and student enterprise network, exfiltrating sensitive student records, intellectual property, or launching ransomware.
- **Mitigation Strategies:**
  1. *Isolated Dedicated VLAN Architecture:* Work with the IT Director prior to deployment to construct a completely segregated, zero-trust Out-of-Band (OOB) Virtual Local Area Network (VLAN) specifically for all smart building automation traffic, with zero direct routing into the university enterprise/student network.
  2. *Mandatory Firmware Security Auditing:* Require all IoT vendors to submit proof of SOC 2 Type II compliance, TLS 1.3 hardware-level cryptographic encryption, and disabled physical debugging ports (e.g., JTAG disabled).
  3. *Zero-Default Password Policy:* Mandate unique, cryptographically random, 16-character machine-generated passwords and 802.1X certificate-based network authentication for every individual device prior to field mounting.
- **Risk Owner:** Alex J. Thompson (Cybersecurity & UAT Lead) & University IT Director.
- **Early Warning Signs / Triggers:**
  - Port scans detecting exposed telnet/HTTP ports (e.g., port 23, 80) on mounted sensor hardware during Task AD.
  - Unauthenticated broadcast traffic detected on IoT subnets.
  - Firmware patches released by sensor manufacturers citing Common Vulnerabilities and Exposures (CVEs) during the installation window.
- **Contingency Plans:**
  - *Automated Network Quarantine:* Automated Intrusion Detection Systems (IDS) immediately isolate compromised switches or sensor clusters at the access-layer port level.
  - *Emergency Firmware Re-flashing:* Alex J. Thompson and IT Security freeze data ingress, pull the affected sensor batch offline, and execute bulk cryptographic re-flashing before restoring network access.

#### RISK-04: Academic Term Disruption During Live Cutover & HVAC Commissioning

- **Risk ID:** RISK-04
- **WBS Reference:** 1.2.1.3 (Task V), 1.2.2.3 (Task W)
- **Risk Category:** Operational Facilities & University Community Impact (Critical Path)
- **Priority Rating:** **HIGH** (Likelihood: 2 [Medium] × Impact: 3 [Severe] = **Score: 6**)
- **Root Cause & Failure Scenario:** During critical path Task V (BMS Integration & Commissioning, Days 201–270) and Task W (HVAC Integration & Commissioning, Days 201–270), technicians must interface digital controls with central heating and air handling units across all 35 buildings. If an unexpected control logic error or sensor wiring inversion occurs during live cutover, entire lecture halls, faculty offices, or research laboratories could suffer complete loss of heating/cooling, pipe freeze conditions in winter, or unlivable temperatures during exams, provoking severe public outcry and academic disruption.
- **Mitigation Strategies:**
  1. *Strict Off-Hours Maintenance Windows:* Mandate that all physical cutover and live loop commissioning occur strictly during scheduled low-occupancy windows (nights 10:00 PM – 5:00 AM, university holidays, and between-semester academic breaks).
  2. *Phased Single-Building Pilot:* Execute commissioning sequentially, beginning with one low-occupancy administrative facility (pilot building) before rolling out to core academic lecture halls and science labs.
  3. *Pre-Cutover Manual Override Verification:* Technicians must physically verify manual override pneumatic bypass valves and mechanical dampers prior to initiating any digital cutover test.
- **Risk Owner:** Robin T. Alvarez (HVAC Integration Lead) & Facilities Director.
- **Early Warning Signs / Triggers:**
  - Sudden spike in occupant temperature complaints submitted through facilities maintenance dispatch during early testing.
  - Thermostat feedback hunting (rapid cycling between heating and cooling loops within 10-minute intervals).
  - Pressure drops or irregular airflow alerts detected on central chiller loops.
- **Contingency Plans:**
  - *Immediate Mechanical Reversion:* On-site HVAC technicians immediately switch manual pneumatic bypass levers, restoring 100% analog manual control within 15 minutes.
  - *Emergency Space Conditioning:* Facilities management deploys portable spot-coolers and temporary heaters stored in campus reserves while control algorithms are debugged.

#### RISK-05: Critical-Path IoT Hardware Supply Chain Lead-Time Delays

- **Risk ID:** RISK-05
- **WBS Reference:** 1.1.1.2 (Task Q), 1.1.2.2 (Task R)
- **Risk Category:** Procurement & Supply Chain (Critical Path)
- **Priority Rating:** **HIGH** (Likelihood: 2 [Medium] × Impact: 3 [Severe] = **Score: 6**)
- **Root Cause & Failure Scenario:** Activity R (Procure and deliver smart control devices, Days 126–165) is on the project Critical Path, directly preceding Activity U (Install and test smart controls in 35 buildings, Days 166–244). Global microchip shortages, supply chain shipping chokepoints, or customs import holds on specialized environmental sensors or smart control relays could delay hardware delivery by 4 to 8 weeks. Because total project float is only 2 days, any delivery delay immediately shifts the Critical Path and pushes final commissioning beyond the March 30, 2028 baseline.
- **Mitigation Strategies:**
  1. *Early Purchase Order Commitment:* Release long-lead purchase orders for smart controls and sensors during Activity D (Vendor Selection, Days 31–70), well in advance of scheduled procurement activities Q and R.
  2. *Dual-Sourcing Strategy:* Require prime suppliers to maintain verified secondary distributor agreements and cross-compatible alternate component lists (Form, Fit, and Function replacements).
  3. *Staged Warehousing:* Stage each building’s devices in a secure campus warehouse just before that building’s installation (Tasks T and U)
- **Risk Owner:** Quinn M. Lewis (Procurement Lead) & Riley S. Harper (Hardware Logistics).
- **Early Warning Signs / Triggers:**
  - Vendor manufacturing lead-time quotes exceeding 12 weeks during Task D contract negotiations.
  - Factory production delay notices or port container backlog notifications received from suppliers.
  - Inability of vendors to provide verifiable Bill of Materials (BOM) tracking numbers by Day 100.
- **Contingency Plans:**
  - *Deploy Approved Alternate Hardware:* Immediately trigger pre-approved secondary vendor purchase agreements for pin-compatible commercial smart thermostats and sensors.
  - *Air-Freight Expedited Transit:* Authorize premium expedited air shipping funded through the PM operational allowance to compress transit time by 15 business days.

#### RISK-06: Machine Learning Energy Optimization Algorithm Underperformance

- **Risk ID:** RISK-06
- **WBS Reference:** 1.3.2.1 (Task K), 1.3.2.2 (Task AA), 1.3.2.3 (Task AC), 1.5.2.1 (Task AF)
- **Risk Category:** Technical Performance & Business Target Realization
- **Priority Rating:** **HIGH** (Likelihood: 2 [Medium] × Impact: 3 [Severe] = **Score: 6**)
- **Root Cause & Failure Scenario:** The project charter establishes a non-negotiable success criterion of a **30% reduction in energy consumption** within 12 months post-commissioning, which underpins the financial justification for Project Sponsor John Doe and the University Board. If the Machine Learning optimization algorithms (developed in Task K and tuned in Task AA) suffer from noisy sensor data, non-linear seasonal weather anomalies, erratic campus room occupancy patterns, or model overfitting, the system may achieve only 10%–15% energy reductions, failing to meet board commitments and jeopardizing project success.
- **Mitigation Strategies:**
  1. *Ensemble Algorithmic Modeling:* Combine advanced ML predictive regression models with proven deterministic ASHRAE rule-based thermodynamic setback standards, ensuring a guaranteed baseline of energy conservation even if neural networks underperform.
  2. *Extended Historical Baseline Training:* Ingest three full years of Chaac University utility billing and sub-metering data during Task K to train models on extreme historical weather events (e.g., polar vortex, heat waves).
  3. *Iterative Simulation & Digital Twin:* Run algorithm code against calibrated digital twin thermodynamic models of university buildings prior to live deployment during Task AA.
- **Risk Owner:** Taylor R. Jennings (Lead ML Engineer) & Sustainability Director.
- **Early Warning Signs / Triggers:**
  - ML validation loss failing to converge during offline model training (Task K).
  - Discrepancies > 10% between predicted energy savings and actual sub-meter readings during initial> 10
  - Model recommending extreme temperature swings that cause immediate facility overrides.
- **Contingency Plans:**
  - *Fallback to Deterministic Schedules:* Revert building automation setpoints to aggressive deterministic ASHRAE time-of-day occupancy setbacks while data scientists retrain models.
  - *Engage External Academic Specialists:* Contract faculty research experts from Chaac University’s Department of Computer Science & Energy Engineering to audit and optimize algorithm hyperparameters.

#### RISK-07: Building Occupant Behavioral Resistance & Physical Sensor Tampering

- **Risk ID:** RISK-07
- **WBS Reference:** 1.1.1.3 (Task T), 1.4.1.1 (Task L), 1.4.2.1 (Task M)
- **Risk Category:** Stakeholder / Change Management & Human Behavior
- **Priority Rating:** **HIGH** (Likelihood: 3 [High] × Impact: 2 [Moderate] = **Score: 6**)
- **Root Cause & Failure Scenario:** University building occupants (professors, researchers, administrative assistants) frequently resist automated climate controls if they perceive a loss of personal autonomy. Staff may place electric space heaters adjacent to smart thermostats, apply adhesive tape or cardboard over passive infrared (PIR) occupancy sensors, or open exterior windows while air handling units are running. Such physical tampering feeds corrupted thermal data into the optimization algorithms, artificially drives up energy consumption, and triggers false equipment error alarms.
- **Mitigation Strategies:**
  1. *Tamper-Resistant Physical Enclosures:* Install all wall-mounted smart thermostats and IoT multi-sensors inside locked, ventilated polycarbonate security lockboxes requiring specialized security keys.
  2. *Algorithmic Plausibility Filtering:* Program the centralized ingestion engine to flag anomalous data patterns (e.g., ambient temperature reading 95°F in winter while adjacent sensors read 68°F) and automatically disregard tampered sensor feeds.
  3. *Campus-Wide Change Management Campaign:* Conduct proactive departmental town halls and informational sessions co-sponsored by the Sustainability Director and Facilities Director explaining comfort benefits and energy savings.
- **Risk Owner:** Facilities Director & Cameron A. Fox (Project Controls / Communications).
- **Early Warning Signs / Triggers:**
  - Maintenance work orders reporting broken lockboxes or sensors blocked by sticky notes/tape.
  - Persistent manual temperature override requests submitted to the facilities helpdesk.
  - Bimodal sensor distributions where specific offices show extreme heat spikes caused by unauthorized space heaters.
- **Contingency Plans:**
  - *Virtual Setpoint Micro-Adjustment:* Allow departmental staff limited local thermal adjustment (±2°F for a 60-minute duration via the mobile app) to restore user agency without destabilizing campus energy efficiency.
  - *Direct Campus Facilities Outreach:* Facilities staff visit offices exhibiting persistent anomalies to remove illegal space heaters and re-educate building occupants.

#### RISK-08: Municipal Building Code Permitting & Regulatory Inspection Holds

- **Risk ID:** RISK-08
- **WBS Reference:** 1.6.2.3 (Task E), 1.6.3.3 (Task AB)
- **Risk Category:** Regulatory, Legal & External Compliance
- **Priority Rating:** **HIGH** (Likelihood: 2 [Medium] × Impact: 3[**Severe**] = **Score: 6**)
- **Root Cause & Failure Scenario:** Installing 5,000+ IoT sensors, control relays, and high-voltage HVAC contactors across 35 buildings requires formal permits and safety compliance inspections from local municipal building inspectors, fire marshals, and state energy regulators. In Assignment 2, regulators were identified as low-interest, high-influence stakeholders with notoriously slow response times. A single failed electrical inspection or delayed safety permit could halt Task AB (Commissioning Gate Review & Regulatory Inspections), preventing formal deliverable verification and project closeout.
- **Mitigation Strategies:**
  1. *Early Permitting Submission:* Submit complete engineering schematics, UL-listed hardware specifications, and electrical load calculations during Task E (Days 31–40), months before physical installation commences.
  2. *Retain Licensed Electrical Engineers of Record (PE):* Require all high-voltage smart control drawings and panel interlocks to be stamped by a state-licensed Professional Engineer prior to municipal submission.
  3. *Weekly Regulatory Liaison Touchpoints:* Assign Reese T. Walker to maintain weekly communication with municipal building code officials to track document reviews.
- **Risk Owner:** Reese T. Walker (Regulatory Compliance Lead) & Dakota L. Hayes (Audit Lead).
- **Early Warning Signs / Triggers:**
  - Permit applications sitting in municipal intake status for > 20 business days without an assigned reviewer.
  - Municipal inspector inquiries regarding emergency HVAC fire-damper shutoff overrides.
  - Revisions requested on electrical panel single-line diagrams.
- **Contingency Plans:**
  - *Escalate Through University Government Relations:* Leverage Chaac University’s Office of Government Relations to request expedited public-university safety inspection scheduling.
  - *Conditional Phased Occupancy Permits:* Request provisional temporary operating certificates on a building-by-building basis so unaffected facilities can proceed to commissioning.

#### RISK-09: Concurrent Critical Path Resource Overlap During Live Testing (Tasks Z & AA)

- **Risk ID:** RISK-09 (Reflects HR SPOF-04 from Assignment 4)
- **WBS Reference:** 1.3.1.2 (Task Z), 1.3.2.2 (Task AA)
- **Risk Category:** Human Resources / Schedule Execution (Critical Path)
- **Priority Rating:** **MEDIUM** (Likelihood: 2 [Medium] × Impact: 2 [Moderate] = **Score: 4**)
- **Root Cause & Failure Scenario:** In the Assignment 4 staffing plan, Task Z (Test predictive maintenance on live data, Days 271–290) is assigned 100% to Alexandra M. Reed, and Task AA (Tune algorithms on live sensor data, Days 271–290) is assigned 100% to Taylor R. Jennings. Both tasks reside on the Critical Path and run simultaneously. The HR baseline designated Alexandra and Taylor as each other's sole backup. If either engineer experiences incapacitation or unexpected leave during these 20 critical days, the other engineer is already operating at 100% capacity (40 hrs/week) and cannot absorb backup duties without violating the strict 40-hour weekly workload cap, forcing a critical path schedule slip.
- **Mitigation Strategies:**
  1. *Pre-Project Cross-Training of Floating Candidate:* Formally cross-train unassigned data engineer Jamie K. Nguyen during pre-project training in both predictive maintenance validation and algorithm tuning.
  2. *Shared Data Pipeline Architecture:* Establish unified data intake schemas and automated unit test scripts during development so that live telemetry verification procedures are standardized.
  3. *Daily Standups During Days 271–290:* Alexandra, Taylor, and backup Jamie conduct daily 15-minute syncs to ensure complete knowledge sharing across both concurrent tasks.
- **Risk Owner:** Jamie K. Nguyen (Secondary Technical Lead) & Alexandra M. Reed.
- **Early Warning Signs / Triggers:**
  - Alexandra or Taylor logging >35 hours in the first week of live testing with <20> 35< 20
  - Delay in receiving live data feeds from Task V / W commissioning handoffs.
  - Unplanned absence or illness reported by either primary resource during Weeks 55–58.
- **Contingency Plans:**
  - *Immediate Deployment of Jamie K. Nguyen:* Immediately assign Jamie K. Nguyen (who has 0% allocated workload during Weeks 55–58) to assume primary operational execution of either Task Z or Task AA.
  - *Mobilize Roster Backup Drew C. Scott:* Activate unassigned candidate Drew C. Scott to assist with basic data logging and manual verification tasks.

#### RISK-10: RF Signal Attenuation & Wireless Dead Zones in Historic Masonry Buildings

- **Risk ID:** RISK-10
- **WBS Reference:** 1.1.1.1 (Task G), 1.1.1.3 (Task T)
- **Risk Category:** Technical / Physical Infrastructure
- **Priority Rating:** **MEDIUM** (Likelihood: 2 [Medium] × Impact: 2 [Moderate] = **Score: 4**)
- **Root Cause & Failure Scenario:** Many of Chaac University’s older academic facilities feature heavy structural construction, including reinforced concrete, thick stone masonry exterior facades, and wire-mesh plaster interior walls. Furthermore, basement mechanical equipment rooms act as natural Faraday cages. Standard wireless IoT communication protocols (e.g., 2.4 GHz Wi-Fi, Zigbee, Bluetooth Mesh) suffer severe radio frequency (RF) attenuation, leading to high packet loss, disconnected sensors, and unreliable sensor telemetry feeds.
- **Mitigation Strategies:**
  1. *Comprehensive Pre-Installation RF Heat-Mapping:* Conduct detailed physical spectrum and RF signal propagation surveys across all 35 buildings during Task G (Sensor Placement Plan) using professional spectrum analyzers.
  2. *Sub-GHz LPWAN Deployment:* Deploy long-range, sub-GHz LoRaWAN (915 MHz) wireless architecture or wired BACnet MS/TP bus lines for sensors mounted inside subterranean mechanical rooms and heavy masonry structures.
  3. *Redundant Cellular Gateways:* Equip critical mechanical penthouses and basements with dedicated 4G/5G industrial cellular IoT gateways to bypass building RF obstacles entirely.
- **Risk Owner:** Jesse F. Morales (Field Design Lead) & Parker E. Simmons (Installation Lead).
- **Early Warning Signs / Triggers:**
  - RSSI signal strength drops below −110 dBm during Task G field walk-throughs.
  - Packet loss exceeding 5%5
  - Inability of wireless gateways to maintain continuous ping connectivity during Day 150 pilot runs.
- **Contingency Plans:**
  - *Hardwired PoE Extenders:* Run plenum-rated Power-over-Ethernet (PoE) structural cabling drops to install local hardwired micro-gateways directly within dead zones.
  - *Deploy Mesh Repeaters:* Place intermediate battery-backed signal repeaters in adjacent corridors to hop RF signals around structural concrete barriers.

#### RISK-11: Predictive Maintenance False-Alarm Saturation & Operator Distrust

- **Risk ID:** RISK-11
- **WBS Reference:** 1.3.1.1 (Task J), 1.3.1.2 (Task Z)
- **Risk Category:** Operational / Facilities System Adoption
- **Priority Rating:** **MEDIUM** (Likelihood: 2 [Medium] × Impact: 2 [Moderate] = **Score: 4**)
- **Root Cause & Failure Scenario:** The predictive maintenance software (developed in Task J and validated in Task Z) utilizes machine learning algorithms to detect early bearing wear, motor vibration anomalies, and thermal degradation in HVAC fans and pumps. If baseline thresholds are tuned with excessive sensitivity, the system will flood facility managers with hundreds of daily false-positive alarms. Technicians will waste valuable labor hours investigating phantom mechanical failures, leading to "alarm fatigue," operator cynicism, and eventual system deactivation or muting by facility personnel.
- **Mitigation Strategies:**
  1. *Dual-Confirmation Alert Architecture:* Program the predictive maintenance engine to require at least two distinct anomalous sensor signatures (e.g., sustained motor vibration spike *and* concurrent temperature rise over 48 continuous operating hours) before generating an automated work order.
  2. *Dynamic Threshold Calibration:* Establish dynamic baselines that automatically adjust for normal transient operational spikes (e.g., equipment startup surges, scheduled campus events).
  3. *Technician Feedback Loop:* Embed an automated "Validate Alarm (True/False)" button within the technician mobile app to continuously feed human ground truth back into the ML classifier.
- **Risk Owner:** Jamie K. Nguyen (Software Dev Lead) & Alexandra M. Reed (Testing Lead).
- **Early Warning Signs / Triggers:**
  - System generating > 25 critical equipment failure alerts per day during early live testing (Task Z).
  - Facilities technicians formally logging complaints regarding dispatched work orders finding normal equipment operation.
  - Facilities Director voicing skepticism during weekly phase-gate meetings.
- **Contingency Plans:**
  - *Immediate Sensitivity Setback:* Temporarily increase anomaly detection threshold multipliers from 2.0𝜎 to 3.5𝜎, restricting alerts to unambiguous, high-probability mechanical failure states.
  - *Manual Engineering Review Filter:* Direct all generated predictive alerts to an engineering queue reviewed weekly by HVAC Lead Robin T. Alvarez before automatic work-order dispatch.

#### RISK-12: Facilities Management Staff Digital Transformation Resistance & Training Gaps

- **Risk ID:** RISK-12
- **WBS Reference:** 1.5.1.1 (Task AJ), 1.5.1.2 (Task Y), 1.5.1.3 (Task AK)
- **Risk Category:** Organizational Change & Human Competency (Critical Path)
- **Priority Rating:** HIGH (Likelihood: 2 [Medium] × Impact: 3[Moderate] = **Score: 6**)
- **Root Cause & Failure Scenario:** The project requires training 50+ university facility management staff across 35 buildings to operate the new digital dashboard, respond to mobile app notifications, and maintain IoT field hardware. As noted in the Stakeholder Analysis, the Facilities Director is a 20-year campus veteran who is protective of his staff and skeptical of "flashy tech." Many union trade staff possess decades of experience with analog pneumatic systems but have limited digital proficiency. If staff struggle with the software or feel threatened by automation, they may bypass the centralized dashboard and continue manual physical maintenance, nullifying the 50% response time reduction target.
- **Mitigation Strategies:**
  1. *Role-Tailored, Hands-On Curriculum:* Design highly practical, scenario-based training modules in Task AJ (developed by Riley S. Harper) focusing on mobile workflows, intuitive tablet interfaces, and one-touch work order completion rather than abstract software architecture.
  2. *Identify Campus Trade Champions:* Recruit 5 influential senior trade technicians to participate in early user acceptance testing (Task AD), transforming them into peer advocates and departmental trainers.
  3. *Phased Micro-Credentialing:* Provide university certificate recognition and professional development incentives for facility technicians completing competency benchmarks.
- **Risk Owner:** Riley S. Harper (Technical Training Lead) & Facilities Director.
- **Early Warning Signs / Triggers:**
  - Low attendance or high cancellation rates during Task Y training cohort scheduling.
  - Competency assessment failure rates exceeding % during initial Task AK evaluations.
  - Direct verbal resistance expressed by maintenance union shop stewards.
- **Contingency Plans:**
  - *1-on-1 Field Shadowing:* Deploy mobile app developers Emerson C. Ray and Jordan F. Blake to spend two weeks shadowing facility crews in the field, providing side-by-side troubleshooting support.
  - *UI Simplification Sprint:* Execute an emergency 5-day UI simplification sprint on the mobile app, stripping out non-essential data views and magnifying primary dispatch buttons.

#### RISK-13: Vendor Contract Disputes, Scope Ambiguity & Uncontrolled Change Orders

- **Risk ID:** RISK-13
- **WBS Reference:** 1.6.2.2 (Task D), 1.6.4.2 (Task AN)
- **Risk Category:** Contractual, Financial & Legal
- **Priority Rating:** **MEDIUM** (Likelihood: 2 [Medium] × Impact: 2 [Moderate] = **Score: 4**)
- **Root Cause & Failure Scenario:** The project relies on multiple external commercial contractors for IoT hardware supply, physical sensor mounting, and proprietary BMS interface integration. External vendors were characterized in the Stakeholder Register as profit-driven and highly sensitive to scope creep. If contract statements of work (SOWs) developed in Task D contain ambiguous wording regarding legacy system firmware patching or installation responsibilities in difficult-to-access historical buildings, vendors will submit aggressive change order requests, costing $25,000-$100,000  per dispute and sparking legal disputes.
- **Mitigation Strategies:**
  1. *Firm-Fixed-Price (FFP) Performance Contracts:* Structure all vendor agreements under strict Firm-Fixed-Price terms with explicit, legally binding Statements of Work and comprehensive Deliverable Acceptance Criteria.
  2. *Milestone-Based Retainage Structure:* Withhold a mandatory 15% financial retainage from all progress payments, payable only upon formal verification and sign-off of deliverables during Task AM/AN.
  3. *Clear Change Control Board (CCB) Procedures:* Establish an ironclad change management protocol in Task F requiring all scope, schedule, or cost alterations to undergo formal impact analysis and written approval by Sponsor John Doe.
- **Risk Owner:** Casey W. Morgan (Project Manager) & University Procurement Office.
- **Early Warning Signs / Triggers:**
  - Vendor redlines on draft Master Services Agreements exceeding 30 clauses during Task D.
  - Contractor inquiries requesting clarification regarding "unforeseen physical site conditions" during early installation.
  - Submission of invoices containing unapproved hourly surcharges.
- **Contingency Plans:**
  - *Structured Dispute Mediation:* Enforce contractually mandated 10-day executive mediation between University Legal Counsel and vendor C-level leadership.
  - *Vendor Default & Bonding Activation:* If a vendor halts work, exercise termination for default, draw on the vendor’s performance surety bond, and transition tasks to qualified secondary contractors.

#### RISK-14: Student Engagement Mobile App Low Adoption & Disinterest

- **Risk ID:** RISK-14
- **WBS Reference:** 1.4.2.1 (Task M), 1.4.2.2 (Task S)
- **Risk Category:** Deliverable Quality & Social Adoption
- **Priority Rating:** **LOW** (Likelihood: 2 [Medium] × Impact: 1 [Minor] = **Score: 2**)
- **Root Cause & Failure Scenario:** Work package 1.4.2 includes developing and deploying a student engagement mobile application to promote campus sustainability, gamify energy savings, and raise green awareness among 25,000 students. If the application features poor UI/UX, lacks compelling incentives, or fails to gain viral traction, app download rates will remain negligible (< 500 downloads). While this does not threaten core building automation or physical energy reduction, it undercuts a visible public relations deliverable promised to Student Government and the Sustainability Director.
- **Mitigation Strategies:**
  1. *Student Government Co-Design:* Actively engage Student Government representatives in UX wireframing and beta testing during Task M to incorporate student-requested features.
  2. *Gamified Campus Competitions:* Integrate  academic department sustainability leaderboards with tangible incentives (e.g., campus dining credits, preferred parking passes, sustainability graduation cords).
  3. *Orientation & Social Media Campaign:* Launch a high-visibility marketing blitz during Fall campus student orientation co-branded with university student clubs.
- **Risk Owner:** Jordan F. Blake (App Developer) & Skylar P. Bennett (Release Lead).
- **Early Warning Signs / Triggers:**
  - Beta-testing signups below 50 students during Task S.
  - App store ratings below 3.0 stars on test flight builds.
  - Zero engagement on Student Government social media promotion posts.
- **Contingency Plans:**
  - *Web-Based Responsive Portal:* Launch a lightweight, mobile-responsive web app accessible via campus QR codes placed on dining hall tables and study lounges, eliminating the download barrier.
  - *Academic Extra-Credit Partnerships:* Partner with environmental science and engineering faculty to offer course extra-credit for student app participation.

#### RISK-15: Post-Project Technical Documentation Deficiencies & Vendor Handoff Gaps

- **Risk ID:** RISK-15
- **WBS Reference:** 1.5.3.1 (Task AE), 1.5.3.2 (Task AG), 1.6.4.1 (Task AM)
- **Risk Category:** Operational Sustainability & Project Handover
- **Priority Rating:** **LOW** (Likelihood: 1 [Low] × Impact: 2 [Moderate] = **Score: 2**)
- **Root Cause & Failure Scenario:** During project closeout (Days 372–390), technical documentation, API endpoints, sensor network topologies, and maintenance troubleshooting guides must be formally handed over to the university facilities team. If documentation generated in Task AE and AG is overly theoretical, poorly indexed, or omits vendor-specific diagnostic codes, facilities technicians will struggle to troubleshoot equipment failures after external vendor contracts expire, leading to gradual system degradation over months 12 to 24.
- **Mitigation Strategies:**
  1. *Standardized Interactive Wiki & Video Guides:* Mandate that technical documentation include video walkthroughs of common sensor calibration tasks, searchable cloud wikis, and interactive single-line diagrams rather than static 500-page PDFs.
  2. *Technician-Led Documentation Walkthrough:* Require facility maintenance leads to execute three simulated field maintenance tasks using only the draft documentation during Task AG before approving sign-off.
  3. *Vendor Warranty Documentation Clause:* Withhold final contract sign-off (Task AN) until external integrators provide full as-built CAD drawings, software source repositories, and licensed API keys.
- **Risk Owner:** Morgan J. Lee (Technical Documentation Specialist) & Facilities Director.
- **Early Warning Signs / Triggers:**
  - Draft documentation delivered late by technical writers in Week 64.
  - Facility technicians reporting inability to locate specific sensor replacement procedures in draft manuals.
  - Missing network port assignment tables discovered during Task AM verification.
- **Contingency Plans:**
  - *Extended 90-Day Vendor SLA Retainer:* Utilize remaining PM operational savings to retain external integration engineers on a 90-day post-handover remote support retainer.
  - *Documentation Sprint:* Dedicate technical writer Morgan J. Lee full-time during project closure to incorporate technician feedback directly into live troubleshooting playbooks.

---

## 4. Next Steps: Preparation for Step 3 (Human-in-the-Loop Review) & Step 4 (Submission)

This completed document concludes **Step 1** (Project Data Compilation) and **Step 2** (AI Risk Register Generation) of Assignment 5.

### Instructions for Group 8 Team Members (Kaushal Kudale & Clayton Stephenson):

1. **Step 3 Execution (Human in the Loop Review):**
   - Copy the markdown content of this baseline risk register into a Microsoft Word document (`Submission/05_Risk.docx`) or Google Doc.
   - **Turn on "Track Changes" (Word) or "Suggesting Mode" (Google Docs).**
   - Perform critical human evaluation:
     - Review the 15 risk rankings and determine whether any risk scores should be adjusted based on team judgment.
     - Refine and strengthen the specific mitigation actions and contingency plans with personal insights.
     - Ensure all tracked edits, additions, and deletions are clearly visible to demonstrate active team collaboration and critical scrutiny over the AI output.
2. **Step 4 Execution (Final Submission):**
   - Save the finalized document showing visible tracked changes or export to PDF as required by course guidelines.
   - Verify file permissions and submit the document/link via Canvas before the posted deadline.
