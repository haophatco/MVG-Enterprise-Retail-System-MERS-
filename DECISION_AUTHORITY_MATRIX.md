---
document_id: MERS-GOV-MTX-002
title: Decision Authority Matrix
version: 1.0.0
status: Draft
owner: PMO
reviewer: PMO
approver: Executive Committee
effective_date: 2026-07-09
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
---

# Decision Authority Matrix

## 1. Mục đích

Ma trận quyền phê duyệt cho lease, design, budget, CAPEX, material, vendor và opening date.

## 2. Nguyên tắc quản trị

| Nguyên tắc | Mô tả |
|---|---|
| Single source of truth | Mỗi thông tin quan trọng có một nguồn chuẩn. |
| Document control | Mỗi thay đổi có owner, version, reviewer và approver. |
| Audit-ready | Tài liệu đủ bằng chứng để kiểm tra và truy vết. |
| AI-ready | Cấu trúc rõ để AI agent đọc và đề xuất. |
| BI-ready | KPI có mã, owner, công thức và nguồn dữ liệu. |

## 3. Liên kết hệ thống

```mermaid
flowchart TD
    A[Document] --> B[Process]
    B --> C[Master Data]
    C --> D[Dashboard]
    C --> E[AI Agent]
    B --> F[Audit Evidence]
```

## 4. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 1.0.0 | 2026-07-09 | Initial draft | PMO |
