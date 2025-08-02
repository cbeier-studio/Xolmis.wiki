> [!WARNING]
> This page is under review and may contain incorrect information.

This page defines the conventions and best practices for writing and reviewing code in the Xolmis project. By sticking to these standards, we ensure clarity, maintainability, and smoother collaboration between contributors.

# Code Formatting Conventions

Consistent formatting makes the codebase easier to read and navigate.

## General Rules

- **PascalCase** for class names and method names

> Example: `TObservationRecord`, `CalculateTaxonScore`

- **camelCase** for local variables and parameters

> Example: `speciesCount`, `recordList`

- **UPPER_CASE** for constants

> Example: `MAX_RECORDS`, `DEFAULT_TIMEOUT`

## Indentation and Spacing

- Use **2 spaces** for indentation (no tabs)
- Always use `begin...end` blocks, even for single-line conditionals
- Place opening `begin` on the same line as control statement

```pascal
if isValid then
begin
  SaveRecord(record);
end;
```

## Comments
- Use **inline comments sparingly**—prioritize meaningful function and unit documentation

# Naming and Structure Guidelines

## Unit Organization

- Group related units under meaningful directories (`core`, `ui`, `services`, etc.)
- Prefix unit names with their domain where possible

> Example: `TaxonomyUtils.pas`, `SyncService.pas` 

## Function Design

- Keep functions **short** and **single-purpose**
- Avoid deep nesting—refactor logic into helper functions where needed
- Use descriptive names that reflect behavior

# Error Handling

## Robust error handling contributes to stability.

- Prefer structured exception handling (`try...except`) over silent failures
- Log meaningful error messages using the appropriate logging unit
- Avoid swallowing exceptions unless there's a justified fallback mechanism

```pascal
try
  ConnectToDatabase();
except
  on E: EDatabaseError do
    LogError('Database connection failed: ' + E.Message);
end;
```

# Code Review Process

All code changes go through a review to ensure quality and consistency.

## When Submitting a Pull Request (PR)

- Provide a concise summary of changes
- Reference related issues (e.g., `Fixes #42`)
- Include screenshots if UI elements were modified
- Run tests and verify cross-platform builds

## Review Checklist

Reviewers should verify:

- [x] Adherence to the Style Guide
- [x] Logical correctness and stability
- [x] Functionality as described
- [x] No unnecessary complexity or duplication
- [x] Adequate test coverage, if applicable

## Approval and Merge

- PRs require **at least one approval** from a core contributor
- Use **Squash and Merge** unless preserving commit history is required

# Useful Tools and Practices

- **FPDoc**: Use for generating documentation from source comments
- **LazLint**: Run periodically to catch style violations
- **Unit Tests**: Add tests for critical modules and bug fixes

# Final Thoughts

This guide is meant to evolve. If you have suggestions or improvements, feel free to open a Wiki edit PR or start a discussion.

Great code isn’t just functional — it’s readable, elegant, and welcoming to the next developer who walks in. Let’s write that kind of code.