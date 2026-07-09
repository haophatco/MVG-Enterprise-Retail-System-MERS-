---
document_id: MERS-AI-SPEC-016
title: AI Construction Progress Monitor
version: 1.0.0
status: Draft
owner: AI Platform
reviewer: PMO
approver: AI Governance Board
effective_date: 2026-07-09
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
---

# AI Construction Progress Monitor

## 1. Agent Purpose

Hỗ trợ ra quyết định dựa trên SOP, master data, KPI, risk, dashboard và audit evidence.

## 2. Business Problem

Giảm thời gian tổng hợp thông tin, phát hiện rủi ro sớm và đề xuất hành động nhất quán với MERS.

## 3. Users

CEO/COO, PMO, Project Manager, Department Owner.

## 4. Inputs

- SOP liên quan
- Master data
- KPI Library
- Risk Library
- Dashboard data
- Audit evidence

## 5. Outputs

- Summary
- Risk alert
- Recommended action
- Checklist gap
- Draft report

## 6. Required Data Sources

Master Data Dictionary, KPI Library, Risk Library, SOPs, dashboard datasets.

## 7. Decision Logic

AI chỉ được đề xuất. Quyết định ảnh hưởng chi phí, thiết kế, vendor, opening date hoặc compliance phải có human approval.

## 8. Human Approval Points

Budget change, vendor selection, design exception, timeline change, store acceptance.

## 9. Escalation Rules

Escalate cho PMO nếu có risk critical, trễ SLA, thiếu audit evidence hoặc KPI vượt ngưỡng.

## 10. Risk Controls

Log prompt, source, output, user, time, approval status và final action.
