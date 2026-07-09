# MVG Enterprise Retail System (MERS) - Enterprise Blueprint v2.0

Document ID: MERS-GOV-BRF-002
Version: 2.0.0
Owner: Mat Viet Group
Purpose: Enterprise blueprint for building the MVG Enterprise Retail System repository with Claude Code.
Status: Draft
Scope: Enterprise Architecture, Governance, PMO, Store Development, Retail Design System, Construction, Store Opening, Operations, Master Data, BI, AI Agents, APIs, Assets, Audit, and Continuous Improvement.

## 1. Executive Objective

Build `MVG-Enterprise-Retail-System`, a long-term enterprise Markdown knowledge base and operating system for Mat Viet Group.

MERS must not be a simple SOP manual. It must become the single source of truth for store expansion, retail design, construction, store opening, operations, data governance, dashboards, PMO control, and AI-assisted decision-making.

The target design must support:

1. 100+ stores.
2. Multi-year store expansion.
3. Standardized retail prototypes.
4. AI-assisted project management.
5. BI dashboards for leadership and departments.
6. PMO governance.
7. Master data consistency.
8. Asset, cost, vendor, and lessons learned databases.
9. Future integration with ERP, CRM, HRM, POS, Power BI, and AI platforms.

## 2. Core Principles

1. Build an enterprise system, not loose documents.
2. Keep folder and file names in English.
3. Write business content in professional Vietnamese.
4. Use Markdown as the primary format.
5. Use Mermaid for workflows, capability maps, process diagrams, and architecture views.
6. Every SOP must connect to checklists, forms, dashboards, KPIs, risks, audit evidence, and AI support.
7. Generate work in phases. Do not create thousands of files in one run.
8. Separate governance, standards, execution documents, data definitions, and assets.
9. Treat master data as a foundation from day one.
10. Design for both human users and AI agents.

## 3. Repository Structure

Create this top-level structure:

```text
MVG-Enterprise-Retail-System/
├── README.md
├── ENTERPRISE_ARCHITECTURE.md
├── BUSINESS_CAPABILITY_MAP.md
├── ENTERPRISE_DATA_MODEL.md
├── MASTER_ROADMAP.md
├── PMO_HANDBOOK.md
├── DOCUMENT_CONTROL.md
├── DOCUMENT_CODING_STANDARD.md
├── ASSET_CODING_STANDARD.md
├── STYLE_GUIDE.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── MASTER_DATA_DICTIONARY.md
├── KPI_LIBRARY.md
├── DECISION_AUTHORITY_MATRIX.md
├── RISK_LIBRARY.md
├── CHANGE_MANAGEMENT_STANDARD.md
├── LESSONS_LEARNED_REPOSITORY.md
├── DESIGN_AUTHORITY_BOARD.md
├── 00_Governance/
├── 01_Strategy/
├── 02_Store_Development/
├── 03_Retail_Design_System/
├── 04_Construction/
├── 05_Store_Opening/
├── 06_Retail_Operation/
├── 07_Visual_Merchandising/
├── 08_Vision_Care/
├── 09_Marketing/
├── 10_Human_Resources/
├── 11_Finance/
├── 12_Procurement/
├── 13_Supply_Chain/
├── 14_IT_Systems/
├── 15_AI_Platform/
├── 16_Business_Intelligence/
├── 17_Templates/
├── 18_Forms/
├── 19_Checklists/
├── 20_Dashboards/
├── 21_AI_Agents/
├── 22_Audit/
├── 23_Training/
├── 24_Assets/
├── 25_APIs/
├── 26_Master_Data/
├── 27_Reference/
├── 28_Project_Archives/
└── docs/
```

## 4. New Top-Level Folder Purpose

### 24_Assets

Store source and reference assets for design, construction, branding, and training.

Expected subfolders:

```text
24_Assets/
├── CAD/
├── DWG/
├── SketchUp/
├── Revit/
├── Lumion/
├── Render/
├── Logo/
├── Brand_Assets/
├── Photos/
├── Videos/
└── Training_Media/
```

### 25_APIs

Define future API contracts and integration standards.

Expected integration targets:

```text
ERP
CRM
HRM
POS
Power BI
AI Platform
Project Management System
Document Management System
Asset Management System
Vendor Portal
```

Each API document must define purpose, source system, target system, data objects, fields, authentication, refresh frequency, error handling, ownership, and audit logging.

### 26_Master_Data

Control enterprise master data used by SOPs, dashboards, AI agents, and integrations.

Master data domains:

```text
Store Code
Project Code
Vendor Code
Contractor Code
Supplier Code
Material Code
Furniture Code
Prototype Code
Region Code
Asset Code
Employee Role Code
Department Code
Cost Category Code
Risk Code
KPI Code
Dashboard Code
AI Agent Code
```

### 27_Reference

Store external or internal reference materials such as regulations, brand manuals, supplier catalogs, technical standards, and sample contracts.

### 28_Project_Archives

Archive completed project documents by store or project code. This folder must preserve final approved documents, lessons learned, audit evidence, photos, punch lists, and post-opening review outputs.

## 5. Enterprise Architecture

Create `ENTERPRISE_ARCHITECTURE.md` as the governing architecture document for the whole repository.

It must include:

1. Business Architecture.
2. Application Architecture.
3. Data Architecture.
4. Technology Architecture.
5. AI Architecture.
6. Repository Architecture.
7. Deployment Architecture.
8. Integration Architecture.
9. Security and Access Architecture.
10. Governance and Operating Model.

Suggested architecture view:

```mermaid
flowchart TD
    A[Business Capabilities] --> B[Processes and SOPs]
    B --> C[Master Data]
    C --> D[Dashboards]
    C --> E[AI Agents]
    B --> F[Forms and Checklists]
    F --> G[Audit Evidence]
    E --> H[Decision Support]
    D --> H
    H --> I[Leadership Governance]
```

## 6. Business Capability Map

Create `BUSINESS_CAPABILITY_MAP.md`.

The capability map must show how MERS connects the full retail lifecycle:

```text
Strategy
↓
Store Development
↓
Site and Lease
↓
Design
↓
Tender and Procurement
↓
Construction
↓
Opening
↓
Operation
↓
Audit
↓
Continuous Improvement
```

Minimum capability groups:

| Capability Group | Example Capabilities |
|---|---|
| Strategy | Network planning, market prioritization, investment planning |
| Store Development | Site selection, feasibility, lease, budget, timeline |
| Design | Prototype, layout, RDS components, design approval |
| Procurement | Tender, vendor selection, PO, contract control |
| Construction | Site handover, fit-out, QA/QC, commissioning |
| Opening | IT readiness, HR readiness, VM setup, launch |
| Operation | Store operations, service quality, asset maintenance |
| Vision Care | Exam room standard, equipment readiness, clinical workflow |
| Marketing | Launch campaign, local activation, opening event |
| Finance | CAPEX, OPEX, payment, budget variance |
| Audit | Compliance, quality audit, retail audit |
| Improvement | Lessons learned, risk trend, process optimization |

## 7. Enterprise Data Model

Create `ENTERPRISE_DATA_MODEL.md`.

Core entity relationships:

```text
Region
↓
Store
↓
Project
↓
Lease
↓
Design Package
↓
Tender Package
↓
Vendor / Contractor
↓
Purchase Order
↓
Material / Furniture / Equipment
↓
Asset
↓
Maintenance
↓
Audit / Lessons Learned
```

Minimum data entities:

```text
Store
Project
Region
Prototype
Site
Lease
Design Package
RDS Component
Material
BOM Item
BOQ Item
Cost Item
Vendor
Contractor
Supplier
Purchase Order
Asset
Defect
Punch List Item
Risk
Issue
Decision
KPI
Dashboard
AI Agent
Lesson Learned
Audit Evidence
```

Every entity must eventually define:

1. Entity purpose.
2. Unique ID format.
3. Required fields.
4. Optional fields.
5. Owner.
6. Source of truth.
7. Related entities.
8. Dashboard usage.
9. AI agent usage.

## 8. Document Coding Standard

Use:

```text
MERS-[DOMAIN]-[TYPE]-[NUMBER]
```

Examples:

```text
MERS-GOV-STD-001
MERS-SD-SOP-001
MERS-RDS-STD-001
MERS-CON-SOP-001
MERS-OPN-CHK-001
MERS-AI-SPEC-001
MERS-BI-DSH-001
MERS-PMO-STD-001
```

Domain codes:

| Domain | Code |
|---|---|
| Governance | GOV |
| Strategy | STR |
| Store Development | SD |
| Retail Design System | RDS |
| Construction | CON |
| Store Opening | OPN |
| Retail Operation | OPS |
| Visual Merchandising | VM |
| Vision Care | VC |
| Marketing | MKT |
| Human Resources | HR |
| Finance | FIN |
| Procurement | PRC |
| Supply Chain | SCM |
| IT Systems | IT |
| AI Platform | AI |
| Business Intelligence | BI |
| PMO | PMO |
| Asset | AST |
| API | API |
| Master Data | MD |
| Audit | AUD |
| Training | TRN |

Type codes:

| Type | Code |
|---|---|
| Standard | STD |
| Policy | POL |
| SOP | SOP |
| Workflow | WFL |
| Checklist | CHK |
| Form | FRM |
| Template | TMP |
| Dashboard | DSH |
| AI Agent Specification | SPEC |
| Guideline | GLD |
| Playbook | PBK |
| Register | REG |
| Matrix | MTX |
| Data Model | DAT |
| API Contract | API |
| Handbook | HBK |
| Library | LIB |

## 9. Asset Coding Standard

Create `ASSET_CODING_STANDARD.md`.

Use asset families:

| Asset Family | Prefix | Example |
|---|---|---|
| Asset | AST | AST-000001 |
| Furniture | FUR | FUR-CAB-0001 |
| Lighting | LGT | LGT-PND-0001 |
| Equipment | EQP | EQP-LEN-0001 |
| POS Equipment | POS | POS-TER-0001 |
| IT Equipment | IT | IT-RTR-0001 |
| Vision Care Equipment | EVC | EVC-REF-0001 |
| Signage | SGN | SGN-EXT-0001 |
| Material | MAT | MAT-WOD-0001 |
| Fixture | FIX | FIX-DSP-0001 |

Every asset record must define:

```text
Asset Code
Asset Name
Asset Family
Store Code
Project Code
Supplier Code
Purchase Date
Warranty Period
Expected Life
Maintenance Cycle
Cost
Status
Owner
Related RDS Component
```

## 10. Mandatory Metadata

Every major document must begin with:

```markdown
---
document_id: MERS-[DOMAIN]-[TYPE]-[NUMBER]
title: [Document Title]
version: 1.0.0
status: Draft
owner: [Role or Department]
reviewer: [Role or Department]
approver: [Role or Committee]
effective_date: YYYY-MM-DD
review_cycle: Quarterly
related_documents:
  - MERS-XXX-XXX-000
---
```

## 11. Mandatory SOP Structure

```markdown
# [SOP Title]

## 1. Purpose
## 2. Scope
## 3. Definitions
## 4. Roles and Responsibilities
## 5. RACI Matrix
## 6. Process Overview
## 7. Detailed Procedure
## 8. Stage Gates
## 9. Inputs and Outputs
## 10. Required Forms and Templates
## 11. Checklist
## 12. KPI and SLA
## 13. Risks and Controls
## 14. Escalation Rules
## 15. Decision Authority
## 16. Dashboard Requirements
## 17. AI Agent Support
## 18. Audit Evidence
## 19. Related Documents
## 20. Revision History
```

## 12. PMO Handbook

Create `PMO_HANDBOOK.md` as the governing handbook for project management.

Minimum sections:

1. PMO mission and operating model.
2. Project lifecycle.
3. Project roles and governance.
4. Stage gate model.
5. Timeline management.
6. Budget management.
7. Risk and issue management.
8. Change request management.
9. Decision management.
10. Vendor and contractor coordination.
11. Project reporting.
12. Dashboard governance.
13. Meeting cadence.
14. Escalation rules.
15. Lessons learned process.
16. PMO templates.
17. AI Project Manager usage rules.

## 13. Decision Authority Matrix

Create `DECISION_AUTHORITY_MATRIX.md`.

It must define who can approve:

```text
New store project
Lease commitment
Prototype selection
Concept design
Technical design
Budget baseline
CAPEX increase
Material change
Vendor selection
Contractor selection
Timeline change
Opening date change
Design exception
Quality exception
Payment approval
Post-opening corrective action
```

Each decision must include:

```text
Decision ID
Decision Name
Threshold
Recommender
Reviewer
Approver
Backup Approver
Required Evidence
SLA
Escalation Rule
Related SOP
```

## 14. KPI Library

Create `KPI_LIBRARY.md`.

KPI categories:

```text
Construction KPI
Design KPI
Retail KPI
Marketing KPI
Vision Care KPI
Store KPI
Vendor KPI
Procurement KPI
Finance KPI
HR KPI
Opening KPI
Maintenance KPI
PMO KPI
AI KPI
```

Each KPI must define:

```text
KPI Code
KPI Name
Business Question
Formula
Data Source
Owner
Target
Frequency
Dashboard
AI Agent Usage
```

Initial KPI examples:

```text
Project On-Time Rate
Project Delay Days
Budget Variance %
Construction Defect Count
Critical Defect Count
Punch List Closure Rate
Store Opening Readiness Score
Vendor Quality Score
Vendor Delay Rate
Design Change Count
Lease Approval Cycle Time
Tender Cycle Time
Fit-Out Duration
QAQC Pass Rate
Post Opening Issue Count
Sales Readiness Score
IT Readiness Score
HR Readiness Score
VM Readiness Score
Customer Experience Readiness Score
Maintenance Response Time
Asset Failure Rate
Cost Benchmark Variance
CAPEX Approval Cycle Time
AI Recommendation Adoption Rate
```

## 15. Retail Design System Upgrade

Create `03_Retail_Design_System/` as a modular design system and physical component library.

Standard prototype codes:

```text
BTP-001 Premium Boutique
BTP-002 EyeCare Boutique
STR-001 Signature Street
STR-002 EyeCare Street
CTR-001 Counter
SIS-001 Shop in Shop
FLG-001 Flagship
EXP-001 Experience Center
```

Prototype selection inputs:

```text
Prototype Code
Store Area
Mall / Street / Hospital / Mixed Use
Customer Segment
CAPEX Range
Revenue Target
Vision Care Requirement
Brand Tier
Local Market Profile
```

RDS component families:

| Family | Prefix | Example |
|---|---|---|
| Facade | FAC | FAC-001 Facade Premium |
| Entrance | ENT | ENT-001 Mall Entrance |
| Cabinet | CAB | CAB-101 Premium Display Cabinet 1200 |
| Island | ISL | ISL-101 Sunglasses Island |
| Lighting | LGT | LGT-201 Luxury Pendant Light |
| Flooring | FLR | FLR-301 Marble Flooring Type A |
| Wall | WAL | WAL-401 Feature Wall EyeCare |
| Vision Care Room | EVC | EVC-501 Essilor Vision Care Room |
| POS Counter | POS | POS-601 Cash Counter Signature |
| Signage | SGN | SGN-701 External Signage |
| Storage | STRG | STRG-801 Backroom Storage |
| Workshop | WKS | WKS-901 Optical Workshop |

## 16. Design Tokens

Create design token standards inside `03_Retail_Design_System/01_Design_Principles/`.

Token groups:

```text
Color
Typography
Spacing
Radius
Shadow
Lighting
Material
Texture
Fixture Finish
Brand Pattern
Iconography
Photography Style
Motion Guideline
```

Initial color tokens:

```text
Primary
Secondary
Luxury Gold
EyeCare Blue
Premium Black
Warm White
Neutral Gray
Accent Red
```

Design tokens must support physical retail design and future digital products such as websites, apps, dashboards, and internal tools.

## 17. BOM Library

Create BOM standards under `03_Retail_Design_System/07_BOM_BOQ/` and master data references under `26_Master_Data/`.

BOM example for one cabinet:

```text
Cabinet
↓
Wood
↓
Laminate
↓
Handle
↓
LED
↓
Glass
↓
Hinge
↓
Lock
```

Every BOM item must include:

```text
BOM ID
Parent Component
Material Code
Material Name
Quantity
Unit
Specification
Supplier Option
Cost Reference
Lead Time
Warranty
Substitute Material
Risk Note
```

## 18. Cost Database

Create cost database standards under `26_Master_Data/Cost_Database/`.

Each cost item must include:

```text
Material Code
Item Name
Unit Cost
Unit
Supplier
Alternative Supplier
Lead Time
MOQ
Warranty
Historical Price
Price Risk
Quality Risk
Last Updated Date
Owner
```

AI agents must be able to use this database to detect price increases, supplier risk, cost variance, and substitution options.

## 19. Lessons Database

Expand `LESSONS_LEARNED_REPOSITORY.md` and create structured subfolders:

```text
28_Project_Archives/Lessons_Learned/
├── Construction/
├── Design/
├── Vendor/
├── Marketing/
├── Opening/
├── Operation/
├── Vision_Care/
└── IT_Systems/
```

Every lesson must include:

```text
Lesson ID
Project Code
Store Code
Category
Issue Description
Root Cause
Impact
Corrective Action
Preventive Action
Related SOP
Related Vendor
AI Tags
Reusable Recommendation
```

## 20. Store Development Stage Gates

```text
SG0 - Strategic Approval
SG1 - Site Identification
SG2 - Site Feasibility
SG3 - Lease Approval
SG4 - Concept Design Approval
SG5 - Technical Design Approval
SG6 - Budget Approval
SG7 - Tender Approval
SG8 - Construction Start
SG9 - Construction Completion
SG10 - QA/QC Acceptance
SG11 - Store Setup Completion
SG12 - Soft Opening
SG13 - Grand Opening
SG14 - Post Opening Review
```

Each stage gate must include entry criteria, required documents, required approvals, SLA, risk checks, decision authority, exit criteria, and audit evidence.

## 21. Expanded AI Agent Portfolio

Create AI agent specifications under `21_AI_Agents/` and connect each agent to SOPs, dashboards, data sources, and human approval points.

Initial 30 AI agents:

```text
MERS-AI-SPEC-001 AI Project Manager
MERS-AI-SPEC-002 AI Site Selection Advisor
MERS-AI-SPEC-003 AI Lease Analyzer
MERS-AI-SPEC-004 AI Store Feasibility Analyst
MERS-AI-SPEC-005 AI Prototype Recommender
MERS-AI-SPEC-006 AI Design Reviewer
MERS-AI-SPEC-007 AI Lighting Checker
MERS-AI-SPEC-008 AI BOQ Generator
MERS-AI-SPEC-009 AI BOM Validator
MERS-AI-SPEC-010 AI Budget Controller
MERS-AI-SPEC-011 AI Tender Reviewer
MERS-AI-SPEC-012 AI Contractor Scorer
MERS-AI-SPEC-013 AI Procurement Advisor
MERS-AI-SPEC-014 AI Vendor Performance Analyst
MERS-AI-SPEC-015 AI Cost Benchmark Analyst
MERS-AI-SPEC-016 AI Construction Progress Monitor
MERS-AI-SPEC-017 AI QAQC Inspector
MERS-AI-SPEC-018 AI Snagging Agent
MERS-AI-SPEC-019 AI Store Acceptance Agent
MERS-AI-SPEC-020 AI Opening Readiness Agent
MERS-AI-SPEC-021 AI Retail Audit Agent
MERS-AI-SPEC-022 AI Visual Merchandising Checker
MERS-AI-SPEC-023 AI Vision Care Readiness Agent
MERS-AI-SPEC-024 AI Customer Flow Analyst
MERS-AI-SPEC-025 AI Maintenance Advisor
MERS-AI-SPEC-026 AI Asset Lifecycle Monitor
MERS-AI-SPEC-027 AI KPI Coach
MERS-AI-SPEC-028 AI PMO Assistant
MERS-AI-SPEC-029 AI CEO Briefing Assistant
MERS-AI-SPEC-030 AI Lessons Learned Agent
```

Each AI spec must include:

```markdown
## 1. Agent Purpose
## 2. Business Problem
## 3. Users
## 4. Inputs
## 5. Outputs
## 6. Required Data Sources
## 7. Decision Logic
## 8. Human Approval Points
## 9. Escalation Rules
## 10. Risk Controls
## 11. Example Prompts
## 12. Example Outputs
## 13. Dashboard Integration
## 14. Related SOPs
## 15. Audit Log Requirements
```

## 22. Expanded Dashboard Portfolio

Create dashboard specifications under `20_Dashboards/`.

Initial 30 dashboards:

```text
MERS-BI-DSH-001 CEO Executive Dashboard
MERS-BI-DSH-002 COO Operations Dashboard
MERS-BI-DSH-003 Project Director Dashboard
MERS-BI-DSH-004 Store Development Portfolio Dashboard
MERS-BI-DSH-005 Site Pipeline Dashboard
MERS-BI-DSH-006 Lease Approval Dashboard
MERS-BI-DSH-007 Design Progress Dashboard
MERS-BI-DSH-008 RDS Compliance Dashboard
MERS-BI-DSH-009 Construction Progress Dashboard
MERS-BI-DSH-010 QAQC Dashboard
MERS-BI-DSH-011 Snagging Dashboard
MERS-BI-DSH-012 Opening Readiness Dashboard
MERS-BI-DSH-013 Grand Opening Dashboard
MERS-BI-DSH-014 Vendor Performance Dashboard
MERS-BI-DSH-015 Contractor Performance Dashboard
MERS-BI-DSH-016 Procurement Dashboard
MERS-BI-DSH-017 Cost Benchmark Dashboard
MERS-BI-DSH-018 Budget Variance Dashboard
MERS-BI-DSH-019 Risk Dashboard
MERS-BI-DSH-020 Issue and Escalation Dashboard
MERS-BI-DSH-021 Retail Operations Dashboard
MERS-BI-DSH-022 Store Performance Dashboard
MERS-BI-DSH-023 Visual Merchandising Dashboard
MERS-BI-DSH-024 Vision Care Dashboard
MERS-BI-DSH-025 Marketing Launch Dashboard
MERS-BI-DSH-026 HR Readiness Dashboard
MERS-BI-DSH-027 IT Readiness Dashboard
MERS-BI-DSH-028 Asset Management Dashboard
MERS-BI-DSH-029 Maintenance Dashboard
MERS-BI-DSH-030 Lessons Learned Dashboard
```

Each dashboard specification must include:

```markdown
## 1. Dashboard Purpose
## 2. Target Users
## 3. Key Questions Answered
## 4. KPI Definitions
## 5. Data Sources
## 6. Filters
## 7. Visual Components
## 8. Alert Rules
## 9. AI Summary Requirements
## 10. Refresh Frequency
## 11. Access Control
## 12. Drill-Down Paths
## 13. Export Requirements
```

## 23. API Documentation Standard

Create API specifications under `25_APIs/`.

Initial API documents:

```text
MERS-API-API-001 ERP Integration Standard
MERS-API-API-002 CRM Integration Standard
MERS-API-API-003 HRM Integration Standard
MERS-API-API-004 POS Integration Standard
MERS-API-API-005 Power BI Dataset Standard
MERS-API-API-006 AI Agent Data Access Standard
MERS-API-API-007 Project System Integration Standard
MERS-API-API-008 Asset Management Integration Standard
MERS-API-API-009 Vendor Portal Integration Standard
MERS-API-API-010 Document Management Integration Standard
```

## 24. Phase 1 Scope: Enterprise Foundation v2.0

Claude Code must create Phase 1 first. Do not create all SOPs yet.

Create these top-level documents with meaningful, audit-ready Vietnamese content:

```text
README.md
ENTERPRISE_ARCHITECTURE.md
BUSINESS_CAPABILITY_MAP.md
ENTERPRISE_DATA_MODEL.md
MASTER_ROADMAP.md
PMO_HANDBOOK.md
DOCUMENT_CONTROL.md
DOCUMENT_CODING_STANDARD.md
ASSET_CODING_STANDARD.md
STYLE_GUIDE.md
CONTRIBUTING.md
CHANGELOG.md
MASTER_DATA_DICTIONARY.md
KPI_LIBRARY.md
DECISION_AUTHORITY_MATRIX.md
RISK_LIBRARY.md
CHANGE_MANAGEMENT_STANDARD.md
LESSONS_LEARNED_REPOSITORY.md
DESIGN_AUTHORITY_BOARD.md
```

Also create `README.md` inside every top-level folder, including folders `24_Assets` to `28_Project_Archives`.

## 25. Phase 2 Scope: Store Development

Create:

```text
02_Store_Development/
├── README.md
├── 01_Standards/
├── 02_SOPs/
├── 03_Workflows/
├── 04_Stage_Gates/
├── 05_Checklists/
├── 06_Forms/
├── 07_Templates/
├── 08_Dashboards/
├── 09_AI_Agents/
└── 10_Audit_Evidence/
```

Initial SOPs:

```text
MERS-SD-SOP-001 Site Acquisition
MERS-SD-SOP-002 Site Feasibility Assessment
MERS-SD-SOP-003 Lease Approval
MERS-SD-SOP-004 Store Prototype Selection
MERS-SD-SOP-005 Project Budget Approval
MERS-SD-SOP-006 Master Timeline Management
MERS-SD-SOP-007 Design Brief Management
MERS-SD-SOP-008 Tender Package Preparation
MERS-SD-SOP-009 Vendor Selection Coordination
MERS-SD-SOP-010 Store Development Stage Gate Review
```

Also create:

```text
Store Development Stage Gate Matrix
Store Development RACI Matrix
Store Development KPI Dictionary
Store Development Risk Register
Store Development Dashboard Specification
AI Project Manager Specification for Store Development
```

## 26. Phase 3 Scope: Retail Design System

Create:

```text
03_Retail_Design_System/
├── README.md
├── 01_Design_Principles/
├── 02_Store_Prototypes/
├── 03_Component_Library/
├── 04_Material_Library/
├── 05_Lighting_Standards/
├── 06_Brand_Experience/
├── 07_BOM_BOQ/
├── 08_Cost_Benchmarks/
├── 09_QAQC/
└── 10_Maintenance/
```

Initial standards:

```text
MERS-RDS-STD-001 Retail Design Principles
MERS-RDS-STD-002 Store Prototype Standard
MERS-RDS-STD-003 Modular Component Standard
MERS-RDS-STD-004 Material Selection Standard
MERS-RDS-STD-005 Lighting Design Standard
MERS-RDS-STD-006 Brand Experience Standard
MERS-RDS-STD-007 BOM and BOQ Standard
MERS-RDS-STD-008 Design Review Standard
MERS-RDS-STD-009 Design Authority Approval Standard
MERS-RDS-STD-010 Design Change Control Standard
MERS-RDS-STD-011 Design Token Standard
MERS-RDS-STD-012 Prototype Coding Standard
```

## 27. Phase 4 Scope: Construction

Initial SOPs:

```text
MERS-CON-SOP-001 Construction Kickoff
MERS-CON-SOP-002 Site Handover
MERS-CON-SOP-003 Civil Works
MERS-CON-SOP-004 MEP Works
MERS-CON-SOP-005 HVAC Works
MERS-CON-SOP-006 Lighting Installation
MERS-CON-SOP-007 Furniture and Joinery Installation
MERS-CON-SOP-008 Signage Installation
MERS-CON-SOP-009 Snagging and Punch List
MERS-CON-SOP-010 Testing and Commissioning
MERS-CON-SOP-011 Store Acceptance
```

## 28. Phase 5 Scope: Store Opening

Initial SOPs:

```text
MERS-OPN-SOP-001 Store Setup
MERS-OPN-SOP-002 IT System Readiness
MERS-OPN-SOP-003 POS Readiness
MERS-OPN-SOP-004 HR Staffing Readiness
MERS-OPN-SOP-005 Training Completion
MERS-OPN-SOP-006 Visual Merchandising Setup
MERS-OPN-SOP-007 Marketing Launch Preparation
MERS-OPN-SOP-008 Soft Opening
MERS-OPN-SOP-009 Grand Opening
MERS-OPN-SOP-010 Post Opening Review
```

## 29. Claude Code Execution Rules

Claude Code must follow these rules:

1. Create the folder structure first.
2. Create Phase 1 top-level enterprise documents second.
3. Create README files for every top-level folder.
4. Do not generate all SOPs in Phase 1.
5. Do not create empty placeholder files unless marked as planned.
6. Use professional Vietnamese for business content.
7. Keep English codes, folder names, and file names.
8. Use consistent metadata in every major document.
9. Use Mermaid diagrams where useful.
10. Cross-link documents using relative links.
11. Keep each file individually useful.
12. Build master data standards before AI and BI expansion.
13. Connect every AI agent to source data, SOPs, dashboards, and human approvals.
14. Connect every dashboard to KPI definitions and data owners.
15. Treat `ENTERPRISE_ARCHITECTURE.md` as the highest-level architectural guide.

## 30. First Claude Code Prompt v2.0

```text
You are building the MVG Enterprise Retail System (MERS), a full enterprise Markdown knowledge base and operating system for Mat Viet Group.

Your first task is Phase 1: Enterprise Foundation v2.0 only.

Create a repository named MVG-Enterprise-Retail-System with the complete folder structure defined in this Enterprise Blueprint v2.0.

Then create meaningful, audit-ready Vietnamese content for:

- README.md
- ENTERPRISE_ARCHITECTURE.md
- BUSINESS_CAPABILITY_MAP.md
- ENTERPRISE_DATA_MODEL.md
- MASTER_ROADMAP.md
- PMO_HANDBOOK.md
- DOCUMENT_CONTROL.md
- DOCUMENT_CODING_STANDARD.md
- ASSET_CODING_STANDARD.md
- STYLE_GUIDE.md
- CONTRIBUTING.md
- CHANGELOG.md
- MASTER_DATA_DICTIONARY.md
- KPI_LIBRARY.md
- DECISION_AUTHORITY_MATRIX.md
- RISK_LIBRARY.md
- CHANGE_MANAGEMENT_STANDARD.md
- LESSONS_LEARNED_REPOSITORY.md
- DESIGN_AUTHORITY_BOARD.md

Also create README.md files inside every top-level domain folder from 00_Governance to 28_Project_Archives.

Rules:

- Use professional Vietnamese for business content.
- Keep folder and file names in English.
- Every governance document must include metadata.
- Use consistent document IDs.
- Use Mermaid diagrams where useful.
- Do not create all SOPs yet.
- Do not create empty placeholder files.
- Make Phase 1 strong enough that future phases can scale to thousands of files without losing consistency.
- Include enterprise architecture, business capability map, enterprise data model, master data, KPI library, PMO standard, decision authority, asset coding, API readiness, AI readiness, and BI readiness from day one.

After finishing, provide:

1. A tree view of the created repository.
2. A summary of all files created.
3. Any assumptions made.
4. Recommended next phase.
```

## 31. Human Review Before Phase 2

Before Claude Code proceeds to Phase 2, MVG leadership should review:

1. Whether the enterprise architecture matches the organization.
2. Whether capability groups reflect actual business ownership.
3. Whether document and asset coding standards are acceptable.
4. Whether master data domains are complete.
5. Whether approval roles in the decision matrix match actual governance.
6. Whether KPI definitions are measurable with current data.
7. Whether RDS prototype codes match commercial strategy.
8. Whether AI agents should be advisory only or allowed to trigger workflow tasks.
9. Whether dashboard ownership and access control are appropriate.
10. Whether PMO cadence and stage gates fit MVG operating rhythm.

## 32. Target End State

The final MERS repository should become:

1. The single source of truth for MVG retail expansion.
2. The operating backbone for store development and opening.
3. The design standard library for every store prototype and component.
4. The control system for quality, cost, timeline, vendor, and risk.
5. The enterprise data foundation for BI dashboards.
6. The knowledge base for AI-assisted project management and executive decision-making.
7. The long-term institutional memory of MVG through project archives and lessons learned.
8. A strategic enterprise asset for Mat Viet Group.

