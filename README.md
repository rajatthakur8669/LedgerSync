# LedgerSync

**Completed** · This repository contains project documentation. The application source code is unpublished.

LedgerSync helps accountants match bank payments to vendor invoices and explain differences while preserving both original records.

## How it works

- The service imports CSV bank statements, compares payments with invoices and flags discrepancies for review.
- Spring Security and JWT authentication restrict access by company and role. Administrators, accountants and auditors work with records for their own company.
- A Spring `@Transactional` operation saves each adjustment and its audit entry together. Reviewers can trace the difference back to the source amounts.

## Example

Invoice #1042 shows ₹12,500. The bank statement records a payment of ₹12,450. An accountant records a ₹50 bank fee to reconcile the difference. Both original amounts remain available for review.

**Technology** — Java 21, Spring Boot, Spring Security, JWT, MySQL, React and Docker.

[Try the interactive example on Rajat Thakur’s portfolio](https://rajatthakur8669.github.io/#ledgersync)
