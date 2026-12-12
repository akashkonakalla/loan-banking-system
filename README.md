# Loan Banking System

A Java console-oriented loan domain exercise that models loan categories and basic eligibility-related checks.

## Features

- Calculate a demonstration rate of interest based on a supplied CIBIL score range.
- Collect age and salary through console input.
- Validate Aadhaar-style 12-digit and PAN-style alphanumeric formats, along with a 10-digit mobile number format.
- Organize loan types using separate classes such as personal, vehicle, house, and gold loans.
- Define common operations through the `LoanOperations` interface.

## Technology

- Java
- Object-oriented programming
- Interfaces and class-based design
- `Scanner` for console input
- Regular expressions for format checks

## Run Locally

### Prerequisite

Install a JDK compatible with the source code.

### Compile and run

Compile the Java source files under `src` into an output directory, then run the class containing the `main` method. For example, from the repository root:

```bash
javac -d out src/com/akash/loanbanking/*.java
```

Then run the main class provided in the project.

## Concepts Practised

- Interfaces and implementation
- Inheritance and polymorphism across loan categories
- Encapsulation and method-based responsibilities
- Conditional logic and input validation
- Regular expressions

## Important Scope Note

The interest-rate calculation and validation routines are illustrative learning logic. They are not official lending criteria, credit decisions, identity verification, or financial advice. The project does not connect to financial institutions or store customer records.

## Author

**Akash Konakalla** · [GitHub](https://github.com/akashkonakalla)
