# Banking Repository Generation Prompts

## Overview

This document contains reusable prompts for generating:

1. Banking Data Dictionary Workbook
2. Banking Enterprise Architecture Repository Workbook

These prompts are designed for Microsoft Copilot, ChatGPT, or other GenAI tools capable of generating structured Excel workbooks.

---

# Prompt 1: Banking Data Dictionary Workbook

## Objective

Create an enterprise-grade Banking Cards Data Dictionary workbook suitable for Data Governance, Data Architecture, Regulatory Compliance, Data Quality, and Metadata Management initiatives.

## Prompt

Create an Excel workbook named:

Banking_Data_Dictionary.xlsx

Generate a sheet named:

Data_Dictionary_V1

Include the following columns exactly in this sequence:

Domain,
SubDomain,
Capability,
BusinessProcess,
Product,
BusinessTerm,
BusinessDefinition,
BusinessRule,
BusinessOwner,
DataSteward,
SubjectArea,
Entity,
EntityDefinition,
Attribute,
AttributeDefinition,
LogicalName,
CanonicalName,
DataDomain,
PhysicalName,
Database,
Schema,
Table,
Column,
SourceSystem,
TargetSystem,
DataType,
Length,
Precision,
Scale,
Nullable,
DefaultValue,
FormatPattern,
Classification,
Sensitivity,
PII,
PCI,
PHI,
EncryptionRequired,
MaskingRequired,
TokenizationRequired,
DQRule,
DQDimension,
ValidValues,
ReferenceData,
RetentionPeriod,
ActiveStatus,
RegulatoryMapping,
LastReviewedDate

Generate at least 50 banking cards and customer-related business terms covering:

- Customer Management
- Identity Management
- Account Management
- Card Management
- Credit Management
- Transaction Management
- Merchant Services
- Fraud Detection
- Collections
- Rewards

Include examples such as:

- Customer ID
- Party ID
- User ID
- First Name
- Last Name
- DOB
- SSN
- Email
- Phone Number
- Account Number
- Credit Limit
- PAN
- Tokenized PAN
- BIN
- Card Status
- Transaction ID
- Merchant ID
- MCC
- Fraud Score
- DPD
- Charge Off Flag
- Reward Balance
- Risk Rating

Apply data governance metadata:

Classification:
- Public
- Internal
- Confidential
- Restricted

Sensitivity:
- Low
- Medium
- High

Include flags:

- PII
- PCI
- PHI
- Encryption Required
- Masking Required
- Tokenization Required

Include data quality controls:

- Completeness
- Accuracy
- Validity
- Consistency
- Timeliness
- Uniqueness

Use realistic banking examples.

Apply professional formatting:

- Dark blue header row
- White bold header text
- Auto filter enabled
- Freeze top row
- Column width optimization

Highlight:

- PII fields in light orange
- PCI fields in light red
- Financial attributes in light yellow

Use PLCC (Private Label Credit Card) as the primary banking product.

---

# Prompt 2: Banking Cards Enterprise Architecture Repository Workbook

## Objective

Create a TOGAF and SAFe aligned enterprise architecture repository for a Banking Cards business domain.

## Prompt

Create an Excel workbook named:

Banking_Cards_EA_Repository.xlsx

Generate the following worksheets:

1. Products
2. Systems
3. Business_Capabilities
4. Operational_Value_Streams
5. Development_Value_Streams
6. Use_Cases
7. Epics
8. Features
9. APIs
10. Events
11. Applications
12. Traceability
13. Data_Dictionary
14. Canonical_Data_Model
15. TOGAF_Mapping
16. SAFe_Mapping
17. ADR_Log
18. RACI
19. NFRs
20. Risks
21. Tech_Standards
22. Portfolio
23. KPIs
24. Governance
25. References

---

## Products Sheet

Include:

Product,
Type,
Network,
ValueStream,
Status

Sample products:

- PLCC
- Dual Card

Status values:

- Active
- Planned
- Retired

Use dropdown validation.

---

## Systems Sheet

Columns:

System,
Domain,
Capability,
Owner,
Criticality

Sample systems:

- Apply
- Underwriting
- Servicing
- Collections

---

## Business Capabilities

Create hierarchy:

L1,
L2,
L3,
Owner

Examples:

Customer → Acquisition → Customer Onboarding

Credit → Decisioning → Credit Assessment

Account → Servicing → Card Maintenance

---

## Operational Value Streams

Columns:

Stage,
Capability,
System

Include stages:

- Prospect
- Underwrite
- Service
- Collect

---

## Development Value Streams

Columns:

Portfolio,
Epic,
Capability,
Feature

Use SAFe terminology.

---

## Use Cases

Columns:

System,
Use Case,
Capability

Examples:

- Submit Application
- Update Address
- Block Card
- Replace Card

---

## Epics

Columns:

Epic,
Portfolio,
Outcome

---

## Features

Columns:

Feature,
Epic,
ART

---

## APIs

Columns:

API,
Provider,
Consumer

Examples:

- CustomerAPI
- CreditDecisionAPI
- CardMaintenanceAPI

---

## Events

Columns:

Event,
Publisher,
Subscriber

Examples:

- CardIssued
- CustomerCreated
- PaymentReceived

---

## Applications

Columns:

Application,
Vendor,
Lifecycle

---

## Traceability

Columns:

System,
UseCase,
Capability,
Epic,
Feature,
API,
Entity

Create end-to-end traceability across architecture layers.

---

## Data Dictionary

Columns:

Domain,
Product,
System,
Attribute,
LogicalName,
Classification

Populate using business-critical card attributes.

---

## Canonical Data Model

Columns:

Entity,
Attribute

Entity examples:

- Customer
- Account
- Card
- Transaction
- Merchant

---

## TOGAF Mapping

Columns:

ADM Phase,
Artifact

Map repository assets to:

- Phase A
- Phase B
- Phase C
- Phase D

---

## SAFe Mapping

Columns:

Portfolio,
Epic,
Capability,
Feature

---

## ADR Log

Columns:

ADR,
Decision,
Status

---

## RACI

Columns:

Artifact,
R,
A,
C,
I

---

## NFRs

Columns:

Category,
Requirement

Examples:

- Security
- Scalability
- Availability
- Compliance

---

## Risks

Columns:

Risk,
Category,
Mitigation

---

## Technology Standards

Columns:

Technology,
Standard

Examples:

- REST/JSON
- Kafka
- OAuth2
- TLS

---

## Portfolio

Columns:

Theme,
Investment

---

## KPIs

Columns:

Metric,
Target

Examples:

- Approval Rate
- Fraud Detection Rate
- Collections Recovery Rate

---

## Governance

Columns:

Board,
Cadence

Examples:

- Architecture Review Board
- Monthly

---

## References

Columns:

Source,
URL

Include references for:

- TOGAF
- SAFe
- PCI DSS
- Banking Architecture
- Data Governance

---

## Formatting Standards

Apply the following consistently across all sheets:

- Dark blue header row (#1F4E78)
- White bold header text
- Auto filter
- Freeze header row
- Professional enterprise formatting
- Consistent column widths
- Data validations where appropriate
- Relationship traceability between business, data, application and technology layers

The repository should be suitable for:
- Enterprise Architects
- Solution Architects
- Data Architects
- Product Managers
- Agile Release Trains
- Banking Transformation Programs

Align all content to a Banking Cards domain using TOGAF, SAFe, Data Governance, and Modern Data Architecture best practices.<img width="178" height="2268" alt="image" src="https://github.com/user-attachments/assets/3d49642c-8973-4047-b94f-cb519ad85af5" />
