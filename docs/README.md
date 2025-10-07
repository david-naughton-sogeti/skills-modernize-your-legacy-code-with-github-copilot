# COBOL Source Documentation

This documentation provides an overview of the COBOL files in the `/src/cobol` directory, describing their purpose, key functions, and business rules related to student accounts.

## File Overview

### `main.cob`
**Purpose:**
- Entry point for the COBOL application.
- Coordinates the execution of student account operations.

**Key Functions:**
- Initializes program variables and environment.
- Calls procedures in `operations.cob` to process student accounts.
- Handles program flow and error management.

**Business Rules:**
- Ensures only valid student records are processed.
- Manages the main loop for account operations.

---

### `operations.cob`
**Purpose:**
- Contains core business logic for student account management.

**Key Functions:**
- Adds, updates, and deletes student accounts.
- Calculates balances and applies transactions.
- Validates account data and enforces business rules.

**Business Rules:**
- Only students with valid IDs can have accounts created or modified.
- Transactions must not result in negative balances unless explicitly allowed.
- Updates must be logged for audit purposes.

---

### `data.cob`
**Purpose:**
- Manages data storage and retrieval for student accounts.

**Key Functions:**
- Reads and writes student account records.
- Interfaces with data files or databases.
- Provides data access routines for other modules.

**Business Rules:**
- Data integrity checks are performed before saving records.
- Student account data must be kept confidential and secure.
- Only authorized operations can modify account data.

---

## Student Account Business Rules Summary
- Student accounts are uniquely identified by student ID.
- All account operations are validated for data integrity and business compliance.
- Transactions and updates are logged for auditing.
- Negative balances are restricted unless permitted by specific rules.
- Data access is controlled to ensure confidentiality and security.

---

For further details, refer to the source code in `/src/cobol` or contact the maintainers.

---

## Sequence Diagram: COBOL App Data Flow

```mermaid
sequenceDiagram
	participant Main as main.cob
	participant Ops as operations.cob
	participant Data as data.cob

	Main->>Ops: Initialize and start account processing
	Ops->>Data: Read student account records
	Data-->>Ops: Return account data
	Ops->>Ops: Validate and process accounts
	Ops->>Data: Update/write account records
	Data-->>Ops: Confirm data update
	Ops-->>Main: Return processing results
	Main->>Main: Handle errors and finalize
```