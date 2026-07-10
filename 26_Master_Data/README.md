# 26_Master_Data

## Purpose

Thư mục này là **Master Data Hub** của toàn bộ MERS. Từ thời điểm này, tất cả dữ liệu gốc phải được đọc, chuẩn hóa và version-control từ đây trước khi tạo SOP, Dashboard, AI Agent, Workflow, Form, Checklist hoặc Automation.

Nếu dữ liệu không nằm trong `26_Master_Data`, dữ liệu đó chưa được xem là source of truth.

## Master Data Rule

1. Không viết SOP nếu chưa có Master Data.
2. Không tạo Dashboard nếu chưa có KPI master data.
3. Không tạo AI nếu chưa có SOP và data source rõ ràng.
4. Không tạo Workflow nếu chưa có RACI.
5. Không tạo Form nếu chưa có SOP.
6. Không tạo Checklist nếu chưa có Stage Gate.
7. Mọi master data đều phải có version, owner, reviewer và approver.

## Standard Master Data Domains

| Domain Folder | Purpose | Primary Output |
|---|---|---|
| Brand | Brand DNA, Brand Constitution, vision, mission, core values, brand promise | Brand Master Data |
| Store | Store code, location, prototype, status, opening date | Store Master Data |
| Vendor | Vendor list, scope, score, risk, warranty | Vendor Master Data |
| Furniture | Cabinet, counter, display, size, material, supplier, cost, CAD/photo | Furniture Master Data |
| Material | Marble, laminate, MDF, glass, inox, lighting, wallpaper, paint, floor | Material Master Data |
| Equipment | Vision care, POS, camera, IT, store equipment, lab equipment | Equipment Master Data |
| Prototype | Boutique, EyeCare, Counter, Street, area, facade, target revenue, staffing | Prototype Master Data |
| Employee | Role, department, store assignment, skill, training | Employee Master Data |
| Project | Project code, stage gate, timeline, budget, owner, status | Project Master Data |
| KPI | KPI code, formula, owner, target, frequency | KPI Master Data |
| Dashboard | Dashboard code, KPI mapping, users, refresh, access | Dashboard Master Data |
| AI | AI agent code, purpose, data source, related SOP, approval point | AI Master Data |

## Sprint 1 Sequence

| Step | Master Data Domain | Output |
|---|---|---|
| 1 | Brand | Brand Constitution |
| 2 | Prototype | Prototype Library |
| 3 | Equipment | Essilor VisionCare and Equipment Library |
| 4 | Furniture | Furniture Library |
| 5 | Material | Material Library |
| 6 | Vendor | Vendor Library |
| 7 | Store | Store Library |
| 8 | Project | Project Library |
| 9 | Employee | Employee / Role Library |
| 10 | KPI | KPI Library |
| 11 | Dashboard | Dashboard Library |
| 12 | AI | AI Agent Library |

## Active Workstream

Current active workstream: `01_Brand_DNA` and `Brand`.

Primary document:

- `01_Brand_DNA/MERS-MD-STD-001_Brand_Constitution.md`
- `Brand/MERS-MD-STD-001_Brand_Master_Data.md`

## Legacy / Specialized Subfolders

The following folders remain available for detailed or legacy references and may be mapped into the standard domains above:

| Existing Folder | Standard Domain |
|---|---|
| 01_Brand_DNA | Brand |
| Store_Codes | Store |
| Vendor_Codes | Vendor |
| Material_Codes | Material |
| Prototype_Codes | Prototype |
| Asset_Codes | Equipment / Furniture / Store Asset |
| KPI_Codes | KPI |
| Cost_Database | Material / Furniture / Equipment / Vendor |
