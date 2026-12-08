<!-- Copyright 2026 The TME-Transformation Authors. Licensed under CC-BY-4.0 (SPDX-License-Identifier: CC-BY-4.0). -->

# 08A Agentic Use Case Ideas & ROI Guide

| Document Metadata | Details |
| :--- | :--- |
| **Document ID** | `AIAF-DOC-08A` (Companion Use Case Ideation & ROI Guide to `AIAF-DOC-07` and `AIAF-DOC-08`) |
| **Document Version** | `v1.0 (Reusable Baseline)` |
| **Target Audience** | AI Center of Excellence (CoE), Digital Transformation Leads, Business Unit Champions, and Enterprise IT Architecture Leads |
| **Primary Internal Owner** | AI Center of Excellence (CoE) Lead & Business Unit Sponsors |
| **Document Status** | Reusable Reference Template & Implementation Baseline (Industry- and Organization-Agnostic) |

**Note: Reusable Reference Template & Non-Prescriptive Accelerator Notice:** This document is provided as a reusable, industry-agnostic reference template and optional starting baseline to help an organization's AI Center of Excellence (CoE) and internal teams ideate, scope, and size agentic AI candidates ahead of formal intake. It is **not** prescriptive. It pairs with [07 Strategic Drivers & Thin-vs.-Valued Work](07_StrategicDriversAndThinValuedWork.md) (`AIAF-DOC-07`) and [08 AI Use Case Intake Cards & Scored Portfolio Backlog](08_AIUseCaseIntakeAndPortfolioBacklog.md) (`AIAF-DOC-08`) so Business Unit Champions do not have to start from a blank page. Every candidate workflow in this guide operates within **Authorized Enterprise Document Repositories & Collaboration Suites** (alongside direct file uploads and public web grounding) with **zero live ERP or ITSM write connectors required in Wave 1**.

## 1. How the AI CoE Can Run a Use-Case Ideation & Scoping Session with This Document

### 1.1 Purpose & Why This Document Exists

When Business Units first gain access to the **Enterprise AI Platform**, teams often struggle with two opposite failure modes: either submitting broad requests that require heavy ERP/ITSM write integrations on Day 1, or requesting custom engineering when built-in no-code capabilities already solve most of the manual friction.

This companion guide addresses both challenges before candidates enter the formal scoring clinic in [AIAF-DOC-08](08_AIUseCaseIntakeAndPortfolioBacklog.md). It enforces three practical scoping rules:

1. **Zero Live ERP or ITSM Write Connectors Required in Wave 1**: All 13 starter workflows (`NC-01` to `NC-10` and `HC-01` to `HC-03`) operate over governed document libraries, collaboration channels, email drafts, and standard spreadsheet or PDF exports stored in **Authorized Enterprise Document Repositories & Collaboration Suites**.
2. **Prioritize No-Code & Low-Code Agents First (Covered by the Included Seat Pool)**: Building and running single-purpose workflows in the **No-Code / Low-Code Agent Builder** (including multi-step workflows, reusable skills, and built-in spreadsheet code analysis) and **Grounded Knowledge Notebooks** draws from the organization's **Included Seat Pool** when configured with standard **Fast / Lightweight and Frontier Reasoning Model Tiers**.
3. **Reserve Code-First Custom Agents Strictly for High-ROI Bottlenecks**: Registering a custom agent in the enterprise catalog is typically covered by platform licensing, whereas hosting and running a **Code-First Agent SDK on Managed Agent Runtime** with stateless tool endpoints and an **Inline Prompt & Output Guardrail API** incurs incremental consumption and engineering maintenance. Custom builds are justified only where built-in no-code ceilings are exceeded and quantified ROI clearly outweighs runtime cost.

### 1.2 Who Normally Produces & Uses This Document Internally

- **Workshop Facilitator**: AI Center of Excellence (CoE) Intake Lead alongside the **AI CoE & Onboarding / Delivery Partner Team**.
- **Nominating Business Stakeholders**: Business Unit Process Owners and Departmental Champions (`L200`) across Operations, Engineering, HR, IT, Commercial, EHS, Procurement, Finance, Legal, and Corporate Communications.
- **Technical & FinOps Reviewers**: Enterprise IT Architecture, Information Security, and Cloud FinOps Leads confirming connector scope, model tiering, and build-path fit before submitting [AIUseCaseCard.md](../Templates/AIUseCaseCard.md).

### 1.3 Recommended Approach: Pre-Clinic Ideation Workshop

Run a focused pre-clinic ideation session ahead of each Wave-1 or Wave-2 intake clinic in [AIAF-DOC-08](08_AIUseCaseIntakeAndPortfolioBacklog.md) using a three-part flow:

1. **Part 1 - Align on Connector & License Boundaries**: Walk Business Unit Champions through **Section 2** so teams understand why Wave 1 relies on **Authorized Enterprise Document Repositories & Collaboration Suites** and when a request stays in **No-Code / Low-Code Agent Builder** versus escalating to **Code-First Agent SDK**.
2. **Part 2 - Select & Adapt from the Starter Menu (`NC-01` to `NC-10` and `HC-01` to `HC-03`)**: Review the 10 no-code/low-code patterns in **Section 3** and the 3 code-first patterns in **Section 4**. Ask each Business Unit to select two to four cohesive, single-owner no-code candidates and zero to two high-ROI code-first candidates if backed by measurable savings.
3. **Part 3 - Convert Shortlisted Ideas into `08` Intake Cards**: Assign a named Business Unit Process Owner, identify the clean authoritative document folder (10 to 30 current final-version files), and draft the one-page [AIUseCaseCard.md](../Templates/AIUseCaseCard.md) (or **Document 08, Section 3.4**) for CoE scoring and, for Tier 2-4 custom agents, downstream specification in [03 Agent Requirement & Design Spec](../ProgramDelivery/03_AgentRequirementAndDesignSpec.md).

## 2. License Coverage & Choosing Between No-Code / Low-Code and Code-First Agents

Understanding what is covered by the **Included Seat Pool** versus what incurs incremental platform runtime consumption prevents unexpected billing surprises and focuses custom engineering effort where it delivers the highest return.

### 2.1 Side-by-Side Build Approach Comparison

| Decision Dimension | No-Code & Low-Code Agents (Primary Recommendation) | Code-First Custom Agents (Selective High-ROI Builds) |
| :--- | :--- | :--- |
| **License & Cost Coverage** | Covered by the **Included Seat Pool** with zero incremental runtime charges when using standard **Fast / Lightweight and Frontier Reasoning Model Tiers** within pooled seat and storage entitlements. | Catalog registration is typically included, but runtime execution incurs ongoing consumption (model tokens, managed runtime compute, tool hosting, and inline guardrail API calls) plus engineering maintenance. |
| **Platform Surfaces** | **No-Code / Low-Code Agent Builder** (multi-step workflows and reusable skills), built-in deep research, and **Grounded Knowledge Notebooks**. | **Code-First Agent SDK on Managed Agent Runtime** with stateless custom tool servers and **Inline Prompt & Output Guardrail API** callbacks. |
| **Spreadsheet & Batch Data Handling** | Built-in spreadsheet code analysis handles uploaded or connected Excel and CSV files within standard per-file size and context limits for ad-hoc analysis. | Required when automated multi-file batch reconciliation exceeds built-in no-code file or token ceilings, requires scheduled folder ingestion, or executes multi-table programmatic joins. |
| **FinOps & Billing Guardrails** | Prefer included first-party model tiers over unbundled external pay-as-you-go endpoints, use federated enterprise connectors to stay within pooled storage, and keep seat overage pay-as-you-go disabled. | Route bulk extraction to the **Fast / Lightweight Model Tier**, reserve the **Frontier Reasoning Model Tier** for complex reasoning, structure prompt prefixes for context caching, and right-size warm runtime instances. |
| **CoE & Delivery Partner Role** | Co-design workflow scope, configure grounding boundaries and system instructions in the **No-Code / Low-Code Agent Builder**, launch with Champions, and clone across departments. | Architect multi-agent orchestration, write deterministic tool code, enforce inline guardrails, and validate against Golden Datasets before the Gateway 2 P2P gate ([AIAF-DOC-11](11_PilotToProductionGatePackage.md)). |
| **ROI & Approval Bar** | **Immediate payback**: Worth building whenever a cohesive workflow saves routine weekly hours for a team, because seat capacity is already funded. | **High ROI bar required**: Must reclaim substantial specialist capacity, avoid external advisory or legal fees, or prevent high-severity compliance and operational errors. |

### 2.2 Quick Decision Flow

```
+-----------------------------------------------------------------------+
|       QUICK DECISION FLOW FOR SHORTLISTING CANDIDATE USE CASES        |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|  STEP 1: CHECK CONNECTOR DEPENDENCY                                   |
|  * Can the workflow run on Authorized Enterprise Document Repositories|
|    & Collaboration Suites and file/CSV exports without live ERP/ITSM  |
|    write-back?                                                        |
|    - NO (Requires live core system writes) -> Defer to later phase.   |
|    - YES (Works with governed documents/exports) -> Go to Step 2.     |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|  STEP 2: CHECK NO-CODE / LOW-CODE FIT                                 |
|  * Can No-Code Agent Builder (workflows, skills, built-in Python) or  |
|    Grounded Knowledge Notebooks using Fast/Frontier Model Tiers solve |
|    most of the manual effort within standard file/token limits?       |
|    - YES -> PRIORITIZE AS NO-CODE / LOW-CODE AGENT (Section 3).       |
|    - NO (Exceeds file/token limits, requires automated batch folder   |
|          joins, or multi-step iterative loops) -> Go to Step 3.       |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------------------------------------------+
|  STEP 3: APPLY THE CODE-FIRST ROI GATE                                |
|  * Does quantified value (specialist hours reclaimed, external fee    |
|    avoidance, or prevented compliance penalties) clearly exceed       |
|    ongoing runtime consumption and engineering maintenance costs?     |
|    - YES -> CANDIDATE FOR CODE-FIRST AGENT SCOPING (Section 4).       |
|    - NO  -> Narrow scope into a No-Code Agent Builder workflow.       |
+-----------------------------------------------------------------------+
```

## 3. Curated Starter Menu of 10 Single-Purpose No-Code & Low-Code Agent Ideas (`NC-01` to `NC-10`)

Each of the ten candidates below is scoped to **one cohesive functional job, one sponsoring Business Unit, and one governed document or collaboration domain**. Keeping HR policy separate from IT helpdesk triage, and 1:1 customer billing replies separate from 1:many disruption advisories, keeps system instructions focused and identity access boundaries clean.

### 3.1 Summary Portfolio Table

| ID | Candidate Agent Name | Sponsoring Business Unit | Authorized Day-1 Sources | Manual Thin Work Eliminated | Expected Operational Value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `NC-01` | **Field & Asset Maintenance Troubleshooting Advisor** | Operations & Engineering | Governed SOP library, equipment OEM PDF manuals | Searching 300-page binders or shared drives for fault codes, repair steps, and safety lockouts | Reclaims weekly field engineer time; reduces repair delays |
| `NC-02` | **Employee HR Policy & New-Hire Onboarding Companion** | HR & L&D | HR policy library, onboarding guides, corporate glossary | Answering repetitive benefits, leave, expense, and first-90-day onboarding questions | High Tier-1 HR query deflection; fewer mentor interruptions |
| `NC-03` | **IT Helpdesk Troubleshooting & Pre-Ticket Triage Agent** | Enterprise IT | Sanitized IT knowledge base exports, corporate email drafts | Guiding repetitive VPN, MFA, and software fixes; chasing incomplete ticket diagnostics | Faster Tier-1 IT resolution; cleaner escalation summaries |
| `NC-04` | **Commercial Proposal & RFP Response Drafter** | Commercial / Sales Ops | Approved proposal library, capability decks, email threads | Hunting across folders for approved operational, security, and sustainability responses | Faster first-draft RFP assembly with cited precedent |
| `NC-05` | **EHS Safety Circular & Incident Root-Cause Synthesizer** | EHS & Operations | Safety SOPs, anonymized incident PDFs, public advisories | Cross-referencing incident histories to draft toolbox briefings and safety alerts | Reclaims weekly EHS time; improves cross-site learning |
| `NC-06` | **Multi-File Vendor Bid & Proposal Comparator** | Procurement & Engineering | Shared tender folders (.docx, .xlsx, .pdf) and direct uploads | Manually comparing 3 to 6 vendor proposals and pricing sheets across SLA and warranty terms | Compresses days of manual bid comparison into minutes |
| `NC-07` | **Customer Service & Billing Dispute Draft Creator** | Customer Operations & Billing | Shared billing inbox, published tariff, fee, and dispute SOPs | Looking up rate rules and contract terms to draft 1:1 replies to customer billing inquiries | Faster dispute turnaround with human approval before send |
| `NC-08` | **Operations Disruption & Customer Advisory Drafter** | Supply Chain / Operations & Customer Comms | Ops chat channels, alert emails, advisory template folders | Synthesizing internal incident threads into 1:many customer advisories and routing updates | Faster, consistent external advisories during disruptions |
| `NC-09` | **Corporate Communications & Brand Alignment Guide** | Corporate Communications | Brand style guide, approved boilerplate, executive comms archive | Rewriting rough regional notes into polished, on-brand announcements and newsletters | Saves weekly comms lead effort; consistent corporate voice |
| `NC-10` | **Cross-Workstream Project & SteerCo Action Tracker Agent** | PMO & Transformation | Meeting transcripts, weekly status decks, email threads | Consolidating actions, owners, deadlines, and blockers across multiple meetings and threads | Reclaims PMO weekly reporting time; fewer missed actions |

### 3.2 Concise Breakdown of `NC-01` to `NC-10`

- **`NC-01` - Field & Asset Maintenance Troubleshooting Advisor (Operations & Engineering)**: Grounded strictly read-only in **No-Code / Low-Code Agent Builder** or **Grounded Knowledge Notebooks** over signed-off OEM PDF manuals and engineering SOPs (zero connection to live operational control systems). Technicians retrieve fault steps, torque tolerances, and safety lockouts on desktop or mobile and generate structured shift handover drafts for supervisor sign-off.
- **`NC-02` - Employee HR Policy & New-Hire Onboarding Companion (HR & L&D)**: Dedicated HR-owned assistant grounded on curated HR policy handbooks and onboarding checklists respecting corporate identity ACLs (kept separate from IT support so HR retains full policy ownership). Deflects routine Tier-1 inquiries with exact policy citations and escalates sensitive personnel questions to human HR partners.
- **`NC-03` - IT Helpdesk Troubleshooting & Pre-Ticket Triage Agent (Enterprise IT)**: Grounded on a governed folder of sanitized top IT resolution guides exported from the ITSM knowledge base (zero live ITSM write connector required). Walks users through self-service VPN, MFA, and software fixes and prepares a structured diagnostic escalation email draft when human IT intervention is needed.
- **`NC-04` - Commercial Proposal & RFP Response Drafter (Commercial / Sales Ops)**: Grounded on an approved Bid & Proposal Library alongside uploaded RFP questionnaires or spreadsheets. Maps each requirement to the closest approved precedent with source citations and flags non-standard commercial, security, or delivery commitments for human commercial review.
- **`NC-05` - EHS Safety Circular & Incident Root-Cause Synthesizer (EHS & Operations)**: Connects **No-Code / Low-Code Agent Builder** or **Grounded Knowledge Notebooks** to curated safety SOPs, anonymized post-incident PDFs, and public regulatory advisories to surface recurring root-cause patterns and draft weekly role-specific toolbox talk briefings.
- **`NC-06` - Multi-File Vendor Bid & Proposal Comparator (Procurement & Engineering)**: Uses built-in spreadsheet code analysis over uploaded or governed tender folders (`.docx`, `.xlsx`, `.pdf`, zero live procurement ERP connector needed) to produce side-by-side vendor price, warranty, and SLA comparison tables in minutes while preserving evaluator traceability.
- **`NC-07` - Customer Service & Billing Dispute Draft Creator (Customer Operations & Billing)**: Workflow connected to the shared billing mailbox and published tariff, fee, and dispute SOPs. Retrieves applicable rate rules and saves policy-cited 1:1 reply drafts for billing officer verification before sending.
- **`NC-08` - Operations Disruption & Customer Advisory Drafter (Supply Chain / Operations & Customer Comms)**: Dedicated assistant separate from 1:1 billing replies, synthesizing internal ops chat alerts and email bulletins against approved advisory templates to draft 1:many customer disruption notices covering affected sites, recovery windows, and contingency options for manager sign-off.
- **`NC-09` - Corporate Communications & Brand Alignment Guide (Corporate Communications)**: Shared assistant or reusable skill grounded on official brand voice guidelines, corporate terminology, and approved boilerplate, turning rough regional bullet points into polished announcements and newsletters.
- **`NC-10` - Cross-Workstream Project & SteerCo Action Tracker Agent (PMO & Transformation)**: Reads meeting transcripts, weekly status decks, and project email threads to compile standardized action registers, named owners, target deadlines, and Steering Committee executive briefs.

## 4. Selective Code-First Custom Agent Candidates & Evergreen TCO / ROI Model (`HC-01` to `HC-03`)

Code-first agents built with a **Code-First Agent SDK on Managed Agent Runtime** execute outside the **Included Seat Pool**. They are justified only where built-in no-code file limits, batch folder ingestion, or multi-step deterministic verification loops cannot be satisfied by the **No-Code / Low-Code Agent Builder**, and where ROI clearly exceeds ongoing consumption and engineering maintenance. Align financial tracking and seat reclamation controls with [09 Value Realization & FinOps SOP](09_ValueRealizationAndSeatGovernanceSOP.md) (`AIAF-DOC-09`) and security controls with [12 AI Impact Assessment & OWASP Controls](12_AIImpactAssessmentAndOWASPControls.md) (`AIAF-DOC-12`).

### 4.1 Five Evergreen Cost Drivers & FinOps Controls

Rather than relying on point-in-time token price tables that shift across model releases, the AI CoE and Cloud FinOps lead should estimate code-first TCO using this **five-component sizing formula** parameterized with live rates from the organization's chosen cloud or model provider:

**Monthly Runtime Cost = `(Monthly Volume x Tokens per Run x (1 - Cache Discount))` + `Warm Compute Hours` + `Inline Guardrail Screening` + `Custom Tool Hosting`** (plus amortized **Initial Build & Maintenance Engineering**).

| Cost Component | Cost Driver & Sizing Formula Input | Relative Weight | Evergreen FinOps Control |
| :--- | :--- | :--- | :--- |
| **1. Engineering Build & Ongoing Maintenance** | One-time architecture, deterministic tool implementation, Golden Dataset evaluation (`AIAF-DOC-13`), Gateway 2 P2P gate (`AIAF-DOC-11`), and ongoing prompt/schema updates. | Fixed / Periodic | Keep each custom agent scoped to one cohesive domain; standardize on a reusable SDK template; validate scope with the **AI CoE & Onboarding / Delivery Partner Team**. |
| **2. Model Token Consumption** | `Monthly Runs x (Input Tokens + Output & Reasoning Tokens) x (1 - Prefix Cache Discount)` across **Fast / Lightweight** and **Frontier Reasoning** model tiers. | **Primary Variable Driver** | Apply **80/20 Fast-vs.-Frontier routing** (bulk extraction on the **Fast / Lightweight Model Tier**; complex reasoning on the **Frontier Reasoning Model Tier**), place static playbooks/documents at the start of the prompt prefix for context caching, and use batch APIs for non-urgent overnight runs. |
| **3. Managed Agent Runtime & Code Sandbox Compute** | `Billable vCPU-hours + GiB-hours` for the **Managed Agent Runtime** and isolated code-execution sandboxes. | **Medium Fixed-Step Driver** | Right-size instance tiers; scale warm instances to **business hours** for Finance/Legal workflows and reserve **24/7 warm compute** strictly for global around-the-clock operations. |
| **4. Inline Guardrail Screening (`Inline Prompt & Output Guardrail API`)** | Total prompt, document, and output tokens inspected via `before_model` and `before_tool` guardrail callbacks (`AIAF-DOC-12`). | **Low Variable Driver** | Screen untrusted uploads and external tool payloads inline; avoid redundant re-screening of already-trusted static system instructions where policy permits while preserving OWASP `LLM01`-`LLM10` coverage. |
| **5. Custom Tool Hosting (`Stateless Managed Tool Hosting`)** | Request count and active execution duration for stateless MCP/REST connectors reading governed document folders or mailboxes. | **Low Variable Driver** | Deploy tool servers as stateless **scale-to-zero** services so idle periods incur zero compute charges; keep **Included Seat Pool** overage pay-as-you-go disabled. |

### 4.2 Summary Portfolio & Relative Cost / ROI Profile

| ID | Candidate Code-First Agent | Why Built-In No-Code Is Not Enough | Day-1 Data Mechanism (Zero Live ERP Write) | Relative Runtime Cost Band | Expected ROI & Payback Profile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HC-01` | **Multi-Entity Financial Trial-Balance & Variance Commentary Agent** (*Corporate Finance*) | Reconciles 30+ entity ERP trial-balance Excel/CSV exports in batch above no-code file/token ceilings using automated folder ingestion, chart-of-accounts mapping, FX normalization, and multi-table Python joins. | Finance controllers export trial balances into a confidential governed Finance folder; the code-first agent reconciles all files and writes a cited variance pack for controller sign-off. | **Medium** (Business-hours warm compute; high deterministic Python offload; batch-eligible) | **Very High ROI**: Reclaims substantial controller hours during monthly/quarterly close, accelerates close timelines, and eliminates manual spreadsheet formula errors. |
| `HC-02` | **Master Service Agreement & Major Commercial Contract Clause Risk Auditor** (*Legal & Commercial*) | Single-turn chat skips or truncates clauses across 150-to-300-page agreements; requires an iterative agent loop stepping through 80+ mandatory fallback clauses without omission. | Reads draft `.docx`/`.pdf` contracts and the approved legal fallback playbook from a confidential Legal Vault folder scoped by identity group ACLs. | **Low to Medium** (High prefix-cache discount across iterative clause loops; business-hours runtime) | **Very High ROI**: Compresses multi-day first-pass contract screening into hours, lowers external legal review spend, and prevents missed liability or indemnity deviations. |
| `HC-03` | **High-Volume Multi-Document Regulatory & Compliance Pack Verifier** (*Regulated Operations / Supply Chain / Compliance*) | Requires high-frequency, line-by-line deterministic cross-checks of regulated IDs, safety classifications, weights, and tariff codes across 5+ documents per operational pack. | Reads incoming PDF/Excel packs from shared operations mailboxes and governed folders, validates against approved compliance rulebooks, and drafts discrepancy alerts. | **Medium to High** (High monthly pack volume; 24/7 warm compute for global ops; mitigated by 80/20 routing) | **High ROI**: Reclaims heavy coordinator capacity at high pack volumes and prevents costly regulatory holds, compliance fines, and dispatch delays. |

### 4.3 Workload Sizing & Optimization Breakdown for `HC-01` to `HC-03`

#### `HC-01` - Multi-Entity Financial Trial-Balance & Variance Commentary Agent (Corporate Finance)

- **Scope Boundary**: Strictly isolated to `D4 Restricted` financial exports under Finance controller governance (ad-hoc single-file spreadsheets remain in the No-Code Builder at zero incremental runtime cost).
- **Sizing & Optimization**: Medium monthly batch volume concentrated around close windows across three sub-agents (Schema Validator, Deterministic Python Variance Sandbox, Executive Commentary Drafter). Offloading arithmetic and FX joins to deterministic Python, running overnight pre-close checks via batch APIs, and scaling warm runtime down outside close windows keep costs predictable.

#### `HC-02` - Master Service Agreement & Major Commercial Contract Clause Risk Auditor (Legal & Commercial)

- **Scope Boundary**: Executes an iterative clause-checking loop across lengthy agreements against an 80+ clause corporate fallback playbook stored in a restricted Legal Vault.
- **Sizing & Optimization**: Moderate monthly contract volume with high repeated context across iterative clause passes. **Prompt prefix ordering for automatic context caching** (placing the static legal playbook and full contract at the start of the prefix, with each changing clause check at the end) delivers the largest token-cost reduction alongside business-hours runtime scaling.

#### `HC-03` - High-Volume Multi-Document Regulatory & Compliance Pack Verifier (Regulated Operations / Supply Chain / Compliance)

- **Scope Boundary**: Validates five or more documents per operational pack at high monthly frequency across regional time zones before operational release.
- **Sizing & Optimization**: High monthly pack throughput requiring low-latency availability. **80/20 Fast-vs.-Frontier routing** (running initial multimodal extraction on the **Fast / Lightweight Model Tier**, deterministic cross-checks in Python, and invoking the **Frontier Reasoning Model Tier** only on flagged discrepancies) plus peak-right-sized warm instances control high-volume spend.

## 5. Recommended Next Steps: Turning Ideation into Scored `08` Intake Cards

Ahead of the next **AI CoE Use-Case Intake & Portfolio Scoring Clinic** ([AIAF-DOC-08](08_AIUseCaseIntakeAndPortfolioBacklog.md)), nominating Business Units should complete four steps:

1. **Shortlist 2 to 4 No-Code or Low-Code Candidates from Section 3**: Focus on cohesive, single-owner workflows where authoritative documents or standard spreadsheets already reside in **Authorized Enterprise Document Repositories & Collaboration Suites**.
2. **Select 0 to 2 Code-First Candidates from Section 4 Only Where ROI Is Clear**: Confirm with the **AI CoE & Onboarding / Delivery Partner Team** that no-code ceilings are genuinely exceeded and size expected consumption using the 5-component formula in **Section 4.1**.
3. **Complete the 1-Page Intake Card ([AIUseCaseCard.md](../Templates/AIUseCaseCard.md) / `AIAF-DOC-08` Section 3.4)**: Record the named **Business Unit Process Owner**, link the **Current Written SOP**, specify the clean **Authoritative Source Folder** (10 to 30 current final-version files), and define the target **Success Metric**.
4. **Review & Score Together with the AI CoE**: Bring completed cards to the Intake Clinic to lock the 6-dimension weighted score, assign Gateway 1 or Gateway 2 routing, configure FinOps guardrails, and initiate [03 Agent Requirement & Design Spec](../ProgramDelivery/03_AgentRequirementAndDesignSpec.md) for Tier 2-4 custom builds.

## References & Standards

- [AI Adoption Framework (AIAF)](../AIAdoptionFramework.md): Parent vendor-agnostic adoption framework defining Use Case Classification, 6-Dimension Prioritization, Non-Human Actors, and the Pilot-to-Production Gate.
- [FinOps Foundation - FinOps for AI](https://www.finops.org/topic/finops-for-ai/): Cloud AI financial governance, token routing, caching, and runtime right-sizing practices (referenced in [References.md](../References.md)).
- [OWASP Top 10 for Large Language Model Applications](https://genai.owasp.org/llm-top-10/): Industry risk taxonomy (`LLM01`-`LLM10`) informing inline guardrail screening on custom agents.
- [03 Agent Requirement & Design Specification](../ProgramDelivery/03_AgentRequirementAndDesignSpec.md): Downstream 3-part PRD required before building any Tier 2-4 custom or tool-using agent.
