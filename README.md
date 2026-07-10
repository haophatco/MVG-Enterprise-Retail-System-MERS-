# MVG Enterprise Retail System (MERS)

MERS là Operating System của Mắt Việt Group, không chỉ là kho SOP. Hệ thống này được xây theo tinh thần Toyota Production System, Apple Human Interface Guidelines và McDonald's Operations Manual: chậm hơn ở nền móng, nhưng đúng ngay từ kiến trúc.

MERS phục vụ mở rộng chuỗi cửa hàng, thiết kế bán lẻ, thi công, khai trương, vận hành, PMO, BI dashboard, automation và AI agents.

## Mục tiêu

1. Chuẩn hóa toàn bộ quy trình phát triển cửa hàng.
2. Tạo single source of truth cho tài liệu, dữ liệu, KPI, risk, asset và vendor.
3. Hỗ trợ mở rộng 100+ cửa hàng với chất lượng đồng nhất.
4. Làm nền tảng cho AI-assisted project management và executive dashboard.
5. Xây dựng tài sản trí tuệ dài hạn của Mắt Việt Group.

## Operating Model

| Vai trò | Trách nhiệm |
|---|---|
| CEO | Product Owner, quyết định nghiệp vụ và phê duyệt định hướng. |
| ChatGPT | Enterprise Solution Architect, thiết kế kiến trúc hệ thống. |
| Claude Code | Document Engineer / Engineering Team, xây tài liệu và code. |
| Gemini | Research Assistant, hỗ trợ nghiên cứu và kiểm chứng bên ngoài. |
| NotebookLM | Knowledge Base, hỗ trợ hỏi đáp và tổng hợp tri thức nội bộ. |
| GitHub | Source of Truth cho version control. |
| Notion/Confluence | Knowledge Portal cho người dùng cuối. |
| Power BI | Dashboard và quản trị KPI. |
| n8n | Automation workflow. |
| AI Agents | Digital Employees hỗ trợ vận hành. |

## Seven Non-Negotiable Rules

1. Không viết SOP nếu chưa có Master Data.
2. Không tạo Dashboard nếu chưa có KPI.
3. Không tạo AI nếu chưa có SOP.
4. Không tạo Workflow nếu chưa có RACI.
5. Không tạo Form nếu chưa có SOP.
6. Không tạo Checklist nếu chưa có Stage Gate.
7. Mọi tài liệu đều phải có Version.

## Cách dùng

- Bắt đầu từ `ENTERPRISE_ARCHITECTURE.md`.
- Đọc `PROJECT_OPERATING_MODEL.md` trước khi bắt đầu sprint mới.
- Sprint 1 bắt đầu từ `26_Master_Data/01_Brand_DNA/MERS-MD-STD-001_Brand_Constitution.md`.
- Dùng `DOCUMENT_CODING_STANDARD.md` và `ASSET_CODING_STANDARD.md` trước khi tạo tài liệu mới.
- Mỗi SOP phải liên kết checklist, form, KPI, dashboard, risk và AI agent.
- Mỗi dashboard phải tham chiếu `KPI_LIBRARY.md` và `MASTER_DATA_DICTIONARY.md`.
- Mỗi AI agent phải có data source, human approval point và audit log.
