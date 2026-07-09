---
document_id: MERS-SD-SOP-010
title: Store Development Stage Gate Review
version: 1.0.0
status: Draft
owner: Store Development
reviewer: PMO
approver: Executive Committee
effective_date: 2026-07-09
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
---

# Store Development Stage Gate Review

## 1. Purpose

Quy trình này chuẩn hóa cách thực hiện Store Development Stage Gate Review trong MERS, đảm bảo tiến độ, chi phí, chất lượng, rủi ro và bằng chứng audit được quản lý đồng nhất.

## 2. Scope

Áp dụng cho dự án cửa hàng mới, cải tạo, di dời, nâng cấp và các hoạt động liên quan đến mạng lưới bán lẻ MVG.

## 3. Definitions

| Term | Definition |
|---|---|
| Stage Gate | Điểm kiểm soát bắt buộc trước khi chuyển giai đoạn. |
| Evidence | Bằng chứng bắt buộc để audit và phê duyệt. |

## 4. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Project Manager | Lập kế hoạch, điều phối và báo cáo tiến độ. |
| PMO | Kiểm soát stage gate, KPI, risk và issue. |
| Department Owner | Cung cấp đầu vào chuyên môn. |
| Approver | Ra quyết định theo Decision Authority Matrix. |

## 5. RACI Matrix

| Activity | PM | PMO | Owner | Approver |
|---|---|---|---|---|
| Prepare input | R | C | A | I |
| Review quality | C | A | R | I |
| Approve gate | C | R | C | A |
| Archive evidence | R | A | C | I |

## 6. Process Overview

```mermaid
flowchart TD
    A[Start] --> B[Collect Inputs]
    B --> C[Review Requirements]
    C --> D[Execute Process]
    D --> E[Check KPI and Risk]
    E --> F{Approval Required?}
    F -->|Yes| G[Submit for Approval]
    F -->|No| H[Archive Evidence]
    G --> H
    H --> I[End]
```

## 7. Detailed Procedure

| Step | Action | Owner | Output |
|---|---|---|---|
| 1 | Xác nhận scope và đầu vào | Project Manager | Scope note |
| 2 | Kiểm tra dữ liệu và tài liệu | PMO | Input checklist |
| 3 | Thực hiện quy trình | Department Owner | Working document |
| 4 | Đánh giá KPI, risk và compliance | PMO | Review record |
| 5 | Trình phê duyệt nếu cần | Project Manager | Approval record |
| 6 | Lưu bằng chứng audit | Project Manager | Audit evidence |

## 8. Stage Gates

Liên kết với stage gate matrix nếu quy trình ảnh hưởng milestone dự án.

## 9. Inputs and Outputs

| Type | Item |
|---|---|
| Input | Project code, store code, scope, timeline, budget, requirement |
| Output | Approved record, checklist, dashboard update, audit evidence |

## 10. Required Forms and Templates

- Project request form
- Approval memo
- Review checklist
- Risk register update

## 11. Checklist

- Scope đã rõ.
- Owner đã được gán.
- KPI đã được cập nhật.
- Risk đã được đánh giá.
- Evidence đã được lưu.

## 12. KPI and SLA

Theo `KPI_LIBRARY.md` và `DECISION_AUTHORITY_MATRIX.md`.

## 13. Risks and Controls

| Risk | Control |
|---|---|
| Đầu vào thiếu | Bắt buộc input checklist |
| Phê duyệt chậm | Escalation theo PMO Handbook |
| Sai master data | Validate theo Master Data Dictionary |

## 14. Escalation Rules

Escalate cho PMO nếu trễ SLA, vượt ngân sách, thay đổi scope hoặc có risk critical.

## 15. Decision Authority

Tham chiếu `DECISION_AUTHORITY_MATRIX.md`.

## 16. Dashboard Requirements

Cập nhật dashboard liên quan về status, risk, issue, cycle time và owner.

## 17. AI Agent Support

AI agent hỗ trợ kiểm tra dữ liệu, tóm tắt rủi ro, đề xuất hành động và tạo báo cáo.

## 18. Audit Evidence

- Approval record
- Checklist
- Dashboard snapshot
- Meeting minutes
- Final approved file

## 19. Related Documents

- `PMO_HANDBOOK.md`
- `KPI_LIBRARY.md`
- `RISK_LIBRARY.md`

## 20. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 1.0.0 | 2026-07-09 | Initial draft | 
Store Development
 |
