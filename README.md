# LedgerSync

**In development** · This repository contains the project design and roadmap. Application code will follow.

## Reconciling a payment

A vendor invoice shows ₹12,500. The bank statement shows ₹12,450 after a ₹50 fee. LedgerSync is designed to flag the difference and let an accountant explain it while preserving the original records.

## Proposed design

A bank entry and an invoice stay separate. A match links the two records, and any adjustment has a reason and an audit entry. Access is scoped to one company and the user’s role.

**Planned stack** — Java 21, Spring Boot, Spring Security, JWT, MySQL, React and Docker.

## Roadmap

- [ ] Import CSV statements, validate amounts and flag duplicate rows.
- [ ] Match transactions to invoices and surface ambiguous pairs for review.
- [ ] Record adjustments and audit entries in one transaction with role-based permissions.

## Acceptance test

Use two fictional companies with the same invoice number. A user from one company should only see that company’s invoice, payment and adjustment history.

[Rajat Thakur · Portfolio](https://rajatthakur8669.github.io/)
