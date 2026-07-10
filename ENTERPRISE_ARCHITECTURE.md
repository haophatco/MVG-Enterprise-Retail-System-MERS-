---
document_id: MERS-GOV-STD-001
title: Enterprise Architecture
version: 1.1.0
status: Draft
owner: PMO
reviewer: PMO
approver: Executive Committee
effective_date: 2026-07-10
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-005
  - MERS-GOV-PBK-001
---

# Enterprise Architecture

## 1. Mục đích

Kiến trúc tổng thể kết nối capability, brand constitution, master data, SOP, dashboard, AI agent, automation và governance. MERS được thiết kế như Operating System của Mắt Việt Group, không phải một kho tài liệu rời rạc.

## 2. Enterprise Delivery Model

| Layer | Tool / Role | Responsibility |
|---|---|---|
| Business Ownership | CEO | Product Owner, quyết định nghiệp vụ và phê duyệt hướng đi. |
| Architecture | ChatGPT | Enterprise Solution Architect, thiết kế hệ thống và chuẩn hóa logic. |
| Engineering | Claude Code | Document Engineer, tạo tài liệu, repository, code và cấu trúc triển khai. |
| Research | Gemini | Research Assistant, hỗ trợ nghiên cứu, benchmark và kiểm chứng. |
| Knowledge Base | NotebookLM | Knowledge portal assistant, hỏi đáp và tổng hợp tri thức. |
| Source Control | GitHub | Source of Truth, version control, pull request, audit trail. |
| Knowledge Portal | Notion/Confluence | Cổng sử dụng nội bộ cho đội ngũ. |
| Dashboard | Power BI | KPI, alert, executive dashboard. |
| Automation | n8n | Workflow automation và notification. |
| Digital Workforce | AI Agents | Digital Employees hỗ trợ PMO, QAQC, opening, audit, CEO briefing. |

## 3. Architecture Dependency Rules

```mermaid
flowchart TD
    A[Brand Constitution] --> B[Master Data]
    B --> C[Retail Design System]
    C --> D[Engineering Standard]
    D --> E[Construction Standard]
    B --> F[KPI Library]
    F --> G[Dashboard]
    B --> H[SOP]
    H --> I[Workflow and RACI]
    I --> J[Forms and Checklists]
    H --> K[AI Agents]
    G --> K
    K --> L[Automation]
    L --> M[Continuous Improvement]
```

The system must not skip dependencies. SOP, dashboard, AI and automation are downstream of master data, KPI, RACI and stage gates.

## 4. Non-Negotiable Rules

1. Không viết SOP nếu chưa có Master Data.
2. Không tạo Dashboard nếu chưa có KPI.
3. Không tạo AI nếu chưa có SOP.
4. Không tạo Workflow nếu chưa có RACI.
5. Không tạo Form nếu chưa có SOP.
6. Không tạo Checklist nếu chưa có Stage Gate.
7. Mọi tài liệu đều phải có Version.

## 5. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 1.0.0 | 2026-07-09 | Initial draft | PMO |
| 1.1.0 | 2026-07-10 | Added ERP-style operating model and architecture dependency rules | Enterprise Architect |
