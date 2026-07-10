---
document_id: MERS-GOV-PBK-001
title: Master Roadmap
version: 1.1.0
status: Draft
owner: PMO
reviewer: PMO
approver: Executive Committee
effective_date: 2026-07-10
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
  - MERS-GOV-STD-005
---

# Master Roadmap

## 1. Mục đích

Lộ trình triển khai MERS theo mô hình Sprint như một dự án ERP. Từ thời điểm này, không dùng tư duy "đi nhanh tạo nhiều file"; mỗi sprint phải hoàn thiện nền móng trước khi mở rộng.

## 2. Master Roadmap 12 Sprint

| Sprint | Tên Sprint | Mục tiêu | Điều kiện hoàn thành |
|---|---|---|---|
| Sprint 0 | Enterprise Foundation | Repository, folder, coding, governance, architecture | GitHub source of truth hoạt động, tài liệu nền tảng có version |
| Sprint 1 | Master Data | Brand, Prototype, Vision Care, Material, Furniture, Equipment, Vendor, Store, Project, Asset, KPI, Dashboard, AI | Master data có owner, code, template, approval và source of truth |
| Sprint 2 | Retail Design System | Biến thiết kế thành hệ thống Lego: facade, door, lighting, furniture, counter, eye test, storage, meeting, workshop | Prototype và component library được duyệt |
| Sprint 3 | Engineering Standard | Tiêu chuẩn kỹ thuật cho civil, MEP, HVAC, lighting, IT, safety | Engineering standard đủ dùng cho tender và construction |
| Sprint 4 | Construction Standard | Tiêu chuẩn thi công, QA/QC, snagging, testing, commissioning | Construction playbook và inspection standard được duyệt |
| Sprint 5 | Store Development | Bắt đầu viết SOP dựa trên master data, RACI, stage gate và KPI | Store development SOPs liên kết đủ checklist/form/dashboard/AI |
| Sprint 6 | Opening | Store setup, IT, HR, VM, marketing launch, soft opening, grand opening | Opening readiness model được chuẩn hóa |
| Sprint 7 | Operation | Retail operation, customer experience, store audit, maintenance | Operating manual cho cửa hàng được duyệt |
| Sprint 8 | Dashboard | Power BI dashboard theo KPI library | Dashboard specs có KPI, owner, data source |
| Sprint 9 | AI Agent | Digital Employees hỗ trợ PMO, QAQC, opening, audit, CEO briefing | AI specs có SOP, data source, approval point, audit log |
| Sprint 10 | Automation | n8n workflow cho notification, approval, checklist, dashboard refresh | Automation có trigger, owner, error handling |
| Sprint 11 | Continuous Improvement | Lessons learned, audit, risk trend, process optimization | Cơ chế cải tiến liên tục vận hành định kỳ |

## 3. Sprint 1 Sequence

Sprint 1 là sprint quan trọng nhất. Nếu Sprint 1 đúng, phần lớn AI, dashboard và SOP phía sau sẽ đúng. Nếu Sprint 1 sai, toàn bộ hệ thống phía sau sẽ sai theo.

| Step | Workstream | CEO Input | Architect Output |
|---|---|---|---|
| 1 | Brand DNA | CEO chỉnh định hướng thương hiệu | Brand Constitution |
| 2 | Prototype Library | CEO duyệt prototype | Prototype master data |
| 3 | Vision Care Standard | CEO bổ sung chuyên môn | Vision Care master standard |
| 4 | Furniture Library | CAD, PDF, catalogue | Furniture master library |
| 5 | Material Library | Hình, catalogue, specification | Material master library |
| 6 | Equipment Library | Danh sách thiết bị | Equipment master library |
| 7 | Vendor Library | Excel vendor | Vendor master library |
| 8 | Store Library | Danh sách cửa hàng | Store master library |

## 4. Sprint Governance Rules

1. Không viết SOP nếu chưa có Master Data.
2. Không tạo Dashboard nếu chưa có KPI.
3. Không tạo AI nếu chưa có SOP.
4. Không tạo Workflow nếu chưa có RACI.
5. Không tạo Form nếu chưa có SOP.
6. Không tạo Checklist nếu chưa có Stage Gate.
7. Mọi tài liệu đều phải có Version.

## 5. Liên kết hệ thống

```mermaid
flowchart TD
    A[Sprint 0 Enterprise Foundation] --> B[Sprint 1 Master Data]
    B --> C[Sprint 2 Retail Design System]
    C --> D[Sprint 3 Engineering Standard]
    D --> E[Sprint 4 Construction Standard]
    E --> F[Sprint 5 Store Development SOP]
    F --> G[Sprint 6 Opening]
    G --> H[Sprint 7 Operation]
    H --> I[Sprint 8 Dashboard]
    I --> J[Sprint 9 AI Agent]
    J --> K[Sprint 10 Automation]
    K --> L[Sprint 11 Continuous Improvement]
```

## 6. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 1.0.0 | 2026-07-09 | Initial draft | PMO |
| 1.1.0 | 2026-07-10 | Converted roadmap from phase model to 12-sprint ERP-style operating roadmap | Enterprise Architect |
