---
document_id: MERS-GOV-STD-005
title: Project Operating Model
version: 1.0.0
status: Draft
owner: Enterprise Architect
reviewer: PMO
approver: CEO
effective_date: 2026-07-10
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
  - MERS-GOV-PBK-001
---

# Project Operating Model

## 1. Purpose

Tài liệu này định nghĩa cách vận hành dự án MERS như một dự án ERP. MERS không được triển khai như một dự án tạo SOP nhanh, mà là một chương trình xây dựng Operating System của Mắt Việt Group.

## 2. Strategic Positioning

| Reference Model | Bài học áp dụng cho MERS |
|---|---|
| Toyota Production System | Hệ thống vận hành phải có nguyên lý, tiêu chuẩn và cải tiến liên tục. |
| Apple Human Interface Guidelines | Ngôn ngữ thiết kế và trải nghiệm phải thống nhất từ gốc. |
| McDonald's Operations Manual | Mỗi cửa hàng phải vận hành nhất quán dù mở rộng quy mô lớn. |

## 3. Role Model

| Role | Person / Tool | Responsibility |
|---|---|---|
| Product Owner | CEO | Quyết định nghiệp vụ, ưu tiên và phê duyệt. |
| Enterprise Solution Architect | ChatGPT | Thiết kế architecture, roadmap, standards và dependency logic. |
| Document Engineer | Claude Code | Xây repository, tài liệu, template, workflow và code. |
| Research Assistant | Gemini | Nghiên cứu benchmark, kiểm chứng thông tin và đề xuất tham khảo. |
| Knowledge Base | NotebookLM | Tổng hợp, hỏi đáp và hỗ trợ truy xuất tri thức. |
| Source of Truth | GitHub | Quản lý version, pull request, audit trail. |
| Knowledge Portal | Notion/Confluence | Cổng nội bộ cho người dùng cuối. |
| Dashboard | Power BI | Trực quan hóa KPI và executive reporting. |
| Automation | n8n | Tự động hóa approval, notification, checklist và data sync. |
| Digital Employees | AI Agents | Hỗ trợ PMO, QAQC, opening, audit, dashboard và CEO briefing. |

## 4. Non-Negotiable Rules

1. Không viết SOP nếu chưa có Master Data.
2. Không tạo Dashboard nếu chưa có KPI.
3. Không tạo AI nếu chưa có SOP.
4. Không tạo Workflow nếu chưa có RACI.
5. Không tạo Form nếu chưa có SOP.
6. Không tạo Checklist nếu chưa có Stage Gate.
7. Mọi tài liệu đều phải có Version.

## 5. Sprint Working Method

| Item | Requirement |
|---|---|
| Sprint Objective | Mục tiêu rõ và đo được. |
| CEO Input | Dữ liệu hoặc quyết định cần CEO cung cấp. |
| Architect Output | Tài liệu kiến trúc hoặc chuẩn hóa. |
| Engineering Output | File, folder, template hoặc code do Claude Code tạo. |
| Quality Gate | Điều kiện để được chuyển sang sprint tiếp theo. |
| Version Control | Mọi thay đổi phải commit vào GitHub. |

## 6. Sprint 1 Principle

Sprint 1 là Master Data. Đây là nền móng quan trọng nhất. Không được viết SOP hàng loạt trước khi hoàn thành dữ liệu gốc.

Sprint 1 sequence:

1. Brand DNA / Brand Constitution.
2. Prototype Library.
3. Vision Care Standard.
4. Furniture Library.
5. Material Library.
6. Equipment Library.
7. Vendor Library.
8. Store Library.
9. Project Library.
10. Asset Library.
11. KPI Library.
12. Dashboard Library.
13. AI Agent Library.

## 7. Quality Control Role

| Control Area | Check |
|---|---|
| Architecture Alignment | Tài liệu có đi đúng architecture không. |
| Naming Consistency | Mã tài liệu, mã asset, mã master data có đúng chuẩn không. |
| Dependency Compliance | Có tạo SOP trước master data hay không. |
| Auditability | Có owner, evidence, version, approver không. |
| AI Readiness | Tài liệu có đủ cấu trúc cho AI đọc và sử dụng không. |

## 8. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 1.0.0 | 2026-07-10 | Initial project operating model | Enterprise Architect |
