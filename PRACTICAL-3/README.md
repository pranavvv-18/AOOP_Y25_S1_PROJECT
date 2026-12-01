# AOOP Practical - Five Java Case Studies

These five Java 17 programs are aligned with the corresponding case-study PDFs.

## Files

1. `CaseStudy1SmartParking.java` - Design by Contract: preconditions, postconditions, invariants, FirstFit, BestFit, ZoneBased and contract tests.
2. `CaseStudy2BankingLSP.java` - Liskov Substitution Principle: `Depositable`, `Withdrawable`, account implementations and substitutability tests.
3. `CaseStudy3CourseRegistration.java` - Role-based interfaces, abstract base class, sealed `Course` hierarchy and ISP.
4. `CaseStudy4PaymentContract.java` - Payment processor contract, SUCCESS/FAILED/PENDING results, three processors, contract tests, saboteur and in-memory idempotency demonstration.
5. `CaseStudy5HospitalSOLID.java` - SRP, OCP, LSP/ISP capability separation, DIP, Strategy, Factory, Observer and Repository patterns.

## Requirements

- JDK 17 or later
- VS Code (optional) with Java extensions, or Windows Command Prompt / terminal

## Compile all files

Open a terminal in this folder and run:

```bash
javac *.java
```

## Run each case study

```bash
java CaseStudy1SmartParking
java CaseStudy2BankingLSP
java CaseStudy3CourseRegistration
java CaseStudy4PaymentContract
java CaseStudy5HospitalSOLID
```

Each file is self-contained and can also be compiled and run separately using the commands in its header.

## Notes

- The programs are educational practical implementations, not production systems.
- Case Study 4 demonstrates idempotency with an in-memory map; a real payment system must persist payment requests and transactions safely.
- Case Study 5 uses an in-memory repository implementation behind a repository interface; the interface allows a database-backed implementation to be substituted.
- Database transactions, real payment gateways, real hospital integrations and production security are outside the scope of these standalone practical programs.
