
# Agentic Payroll Orchestration Platform-with-Tax-Pension-Integration

> **Note:** The production implementation of the Mercy AI Workforce Operator is maintained in a private repository. Demonstrations and implementation details are available upon request.

An AI-native workforce, timesheets, tax, pension, and payroll operations system that automates gross-to-net processing using live government tax instructions, pension eligibility workflows, and downstream payroll portal submissions. The platform combines agentic AI, rules engines, human approval checkpoints, and API-driven compliance flows to calculate payroll, validate deductions, orchestrate pension enrolment, and submit statutory payroll and contribution data with full auditability. 

## Overview

This repository contains an **agentic payroll and compliance platform** that connects workforce operations with payroll execution. It ingests staff, shifts, timesheets, pay rates, tax instructions, pension notifications, and benefits data, then uses AI-assisted orchestration to calculate payroll, identify anomalies, prepare compliance submissions, and push outputs into external payroll and pension systems. 

The platform is designed around a dual-rail compliance model:
- **Tax rail** for government payroll instructions and statutory payroll submissions. 
- **Pension rail** for auto-enrolment notifications, contribution calculations, and pension submission workflows. 

## Problem Statement

Payroll operations in staffing-heavy businesses are fragmented across timesheets, HR systems, tax portals, pension portals, and finance tools. Manual processing increases the risk of calculation errors, missed submissions, duplicate payroll, pension misclassification, and insufficient audit trails. 

This project solves that by creating a central orchestration layer where AI agents pull official tax instructions, evaluate pension status, validate payroll inputs, flag inconsistencies, and submit compliant payroll outputs through governed workflows. 

## Core Capabilities

- Pulls employee tax instructions from official government payroll APIs before each pay run. 
- Calculates gross-to-net payroll using approved timesheets, pay rules, tax rules, and pension rules. 
- Uses AI agents to detect missing data, outliers, duplicate payroll, unexpected rate changes, and compliance exceptions. 
- Applies pension logic using enrolment notifications and contribution rules received through payroll-facing pension workflows.
- Generates statutory submission payloads for payroll and pension contribution reporting.
- Maintains audit trails across approvals, recalculations, issued payroll, paid payroll, and compliance submissions.

## Agentic Architecture

The platform uses a multi-agent orchestration model.

### 1. Ingestion Agent
Collects staff records, shifts, timesheets, approved hours, rate cards, tax IDs, pension status, and benefit inputs from internal systems and partner sources. It validates field completeness before payroll starts. 

### 2. Tax Agent
Pulls current payroll tax instructions from government payroll APIs, including employee-level tax notifications and payroll reporting interfaces. It prepares tax context for the pay run and flags stale or missing instructions. 

### 3. Pension Agent
Processes pension enrolment notifications, contribution rates, worker eligibility, opt-in or opt-out status, and contribution submission readiness. It updates the payroll worker profile with pension contribution rules before calculation. 

### 4. Payroll Calculation Agent
Builds the pay run from gross pay, tax-relievable pension logic, statutory deductions, benefits treatment, and net pay outputs. It also produces payroll line items, summaries, employer contribution totals, and exception lists. 

### 5. Compliance Agent
Assembles and validates submission payloads for payroll and pension reporting, checks mandatory fields, and tracks submission IDs, timestamps, and responses. It manages retry, reconciliation, and evidence capture. 

### 6. Review Agent
Escalates anomalies for human approval, such as missing tax records, unusual contribution spikes, disputed timesheets, duplicate payroll issuance, and failed submissions. It keeps a full approval and correction trail. 

## End-to-End Workflow

1. Ingest approved workforce data, including employee master records, shifts, timesheets, and pay rates. 
2. Pull tax notifications from the government payroll API before payroll calculation. This pattern is based on RPN-style employee tax retrieval and PSR-style payroll submission models. 
3. Pull pension enrolment and contribution notifications through the pension workflow rail. This pattern is based on AEPN-style employer notifications and AECS-style contribution submission flows. 
4. Validate all required payroll inputs, including tax identifiers, rates, pension status, and payable hours. 
5. Calculate gross pay from approved hours and applicable rate rules. 
6. Apply taxable benefits and tax-relievable pension rules where applicable, then calculate PAYE-style income tax, USC-style social charge, PRSI-style insurance contributions, and any instructed local deductions.
7. Generate draft payslips, payroll journals, employer contribution totals, and exception reports. 
8. Route exceptions to human review and release valid payroll for final approval. 
9. Submit statutory payroll data to the government payroll portal. This follows documented payroll submission API models. 
10. Submit pension contribution data to the pension administration rail and reconcile totals against the pay run. 
11. Store all acknowledgements, submission references, snapshots, and audit logs for traceability. 

## Workflow Diagram

```mermaid
flowchart TD
    A[Staff + Shifts + Timesheets + Pay Rates] --> B[Ingestion Agent]
    B --> C[Tax Agent]
    B --> D[Pension Agent]
    C --> E[Tax Instructions Pulled]
    D --> F[Pension Notifications Pulled]
    E --> G[Payroll Calculation Agent]
    F --> G
    G --> H[Gross Pay + Deductions + Net Pay]
    H --> I[Exception / Anomaly Check]
    I -->|Needs review| J[Human Approval Queue]
    I -->|Valid| K[Compliance Agent]
    J --> K
    K --> L[Government Payroll Submission]
    K --> M[Pension Contribution Submission]
    L --> N[Submission Acknowledgements]
    M --> N
    N --> O[Audit Logs + Reconciliation + Reporting]
```

## Image Workflow

The image workflow explains how payroll data moves through the agentic system from workforce events to statutory submission. It should visually show data ingestion, AI validation, tax and pension retrieval, payroll calculation, approval, compliance submission, and reconciliation as separate stages connected by directional arrows. The tax rail and pension rail should run in parallel and merge at payroll calculation and compliance orchestration. 

### Image Prompt

<img width="562" height="943" alt="image" src="https://github.com/user-attachments/assets/78199646-1373-4ac4-85d1-1aa1b858892e" />
 


## Structure

```text
agentic-payroll-platform/
├── apps/
│   ├── web/
│   ├── admin/
│   └── worker-portal/
├── services/
│   ├── ingestion-service/
│   ├── tax-service/
│   ├── pension-service/
│   ├── payroll-engine/
│   ├── compliance-service/
│   └── audit-service/
├── agents/
│   ├── ingestion-agent/
│   ├── tax-agent/
│   ├── pension-agent/
│   ├── payroll-agent/
│   ├── compliance-agent/
│   └── review-agent/
├── integrations/
│   ├── government-payroll-api/
│   ├── pension-portal/
│   ├── payroll-portal/
│   └── accounting/
├── docs/
│   ├── architecture.md
│   ├── workflow.md
│   ├── payroll-calculation.md
│   ├── pension-processing.md
│   └── compliance-submissions.md
└── README.md
```

## Feature List

- Agentic orchestration for payroll and compliance operations. 
- API-based tax instruction retrieval and payroll submission preparation. 
- Pension auto-enrolment workflow support with contribution submission orchestration. 
- Workforce modules for staffing, shifts, timesheets, approvals, and payroll status tracking.
- Audit-first payroll operations with exception routing and approval checkpoints. 
- Extensible integration layer for payroll portals, pension portals, and finance systems. 

## GitHub About

AI-native payroll and compliance platform that automates workforce-to-payroll operations using government tax APIs, pension enrolment workflows, payroll submissions, contribution reporting, exception handling, and human-in-the-loop approval controls. [1] [3] [8]
