## Business Process Overview

FinCore Solutions GmbH manages financial transactions and payment operations for business clients (B2B).

The process begins when a financial transaction is registered by the Finance Department in the FinCore ERP system.

After registration, transaction data is made available for integration. An Integration Service identifies pending transactions, organizes them into batches, and sends them to FinCore Analytics through a REST API.

FinCore Analytics validates, processes, and stores the received transaction data. The processed information is then used to generate reports for management.

The accuracy and completeness of this process are essential to ensure that financial reports reflect the transactions registered in the ERP system.

## 2. Transaction Processing Workflow

The transaction processing workflow consists of the following steps:

### 2.1 Transaction Registration

The Finance Department registers financial transactions in the FinCore ERP system.

Each transaction receives a unique Transaction ID to ensure identification and traceability across the enterprise applications.

### 2.2 Transaction Storage

The FinCore ERP stores transaction records in its database, maintaining the original transaction information.

Each record includes financial information and two independent status fields:

- **Transaction Status:** represents the financial status of the operation (Pending, Completed, or Cancelled).
- **Integration Status:** represents the data integration progress (Pending, Sent, Processed, or Failed).

### 2.3 Integration Eligibility

The Integration Service identifies transactions eligible for data transfer according to the following business rules:

- Completed transactions are eligible for integration.
- Cancelled transactions are eligible for integration, preserving their financial status.
- Pending transactions are not sent until their financial status changes.

These rules help ensure that only appropriate transaction records are transferred to FinCore Analytics.
