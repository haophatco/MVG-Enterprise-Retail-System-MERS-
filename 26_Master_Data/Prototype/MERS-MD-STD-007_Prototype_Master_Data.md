---
document_id: MERS-MD-STD-007
title: Prototype Master Data
version: 0.1.0
status: Draft
owner: TBD
reviewer: Enterprise Architect
approver: CEO / PMO
effective_date: 2026-07-10
review_cycle: Quarterly
related_documents:
  - MERS-GOV-STD-001
  - MERS-GOV-STD-005
---

# Prototype Master Data

## 1. Purpose

Store prototype code, area, facade, depth, revenue target, customer target and staffing model.

## 2. Source of Truth

This document defines the master data structure for $(System.Collections.Hashtable.Folder). All downstream SOPs, dashboards, AI agents, checklists, forms and automations must reference this source before creating operational content.

## 3. Required Fields

| Field | Description | Required |
|---|---|---|
| Code | Unique master data code | Yes |
| Name | Business name | Yes |
| Category | Data grouping | Yes |
| Owner | Business owner | Yes |
| Status | Draft / Active / Deprecated | Yes |
| Source File | Original input file or Drive link | Yes |
| Notes | Additional context | No |

## 4. Data Quality Rules

1. Code must be unique.
2. Owner must be assigned.
3. Status must be clear.
4. Source file or source link must be recorded.
5. Data cannot be used by SOP, dashboard or AI if status is not Active or Approved for Draft Use.

## 5. Downstream Usage

| Consumer | Usage |
|---|---|
| SOP | Process input and reference data |
| Dashboard | KPI dimension and filter |
| AI Agent | Reasoning and recommendation context |
| Checklist | Validation criteria |
| Automation | Trigger and routing logic |

## 6. Revision History

| Version | Date | Change | Owner |
|---|---|---|---|
| 0.1.0 | 2026-07-10 | Initial master data domain file | Enterprise Architect |
