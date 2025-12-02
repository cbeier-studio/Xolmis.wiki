> [!WARNING]
> This page is under review and may contain incorrect information.

This page defines the conventions and best practices for writing and reviewing code in the **Xolmis** project. By sticking to these standards, we ensure clarity, maintainability, and smoother collaboration between contributors.

# Code Formatting Conventions

Consistent formatting makes the codebase easier to read and navigate.

## General Rules

- **PascalCase** for class names and method names

> Example: `TSighting`, `CalculateTaxonScore`

- **camelCase** for local variables, parameters, component names, and resource strings

> Example: `speciesCount`, `recordList`

- **UPPER_CASE** for constants

> Example: `MAX_RECORDS`, `DEFAULT_TIMEOUT`

## Indentation and Spacing

- Use **2 spaces** for indentation (no tabs).
- Always use `begin...end` blocks, even for single-line conditionals.
- Place `begin` and `else` statements on a new line.

```pascal
if isValid then
begin
  SaveRecord(record);
end
else
begin
  Exit;
end;
```

## Comments

- Use **inline comments sparingly**—prioritize meaningful function and unit documentation.
- Document public methods, classes, and types using **FPDoc** in Lazarus IDE.

# Naming and Structure Guidelines

## Unit Organization

- Group related units under meaningful directories (`data`, `models`, `utils`, etc.).
- Use **lower case** for unit names.
- Prefix unit names with their domain where possible.

Prefix | Domain or Purpose | Subfolder | Example
--- | --- | --- | ---
`data_` | Database related units | `/source/data` | `data_consts.pp`
`udm_` | Data module units | `/source/data modules` | `udm_main.pp`
`ucfg_` | Settings dialogs | `/source/dialogs` | `ucfg_database.pp`
`udlg_` | Utilitary dialogs | `/source/dialogs` | `udlg_about.pp`
`ulst_` | Multiple selection list dialogs | `/source/dialogs` | `ulst_moltlimits.pp`
`ubatch_` | Batch insert dialogs | `/source/edit_dialogs` | `ubatch_bands.pp`
`uedt_` | Edit dialogs | `/source/edit_dialogs` | `uedt_capture.pp`
`models_` | Data model units | `/source/models` | `models_breeding.pp`
`io_` | File import and export units | `/source/io` | `io_csv.pp`
`ufrm_` | Forms that open in tabs | `/source/screens` | `ufrm_customgrid.pp`
`utils_` | Utilitary units | `/source/utils` | `utils_backup.pp`

## Function Design

- Keep functions **short** and **single-purpose**.
- Avoid deep nesting—refactor logic into helper functions where needed.
- Use descriptive names that reflect behavior.

## Naming Components

- Prefix the component name with some lower-case letters that identify the component class, plus a unique descriptive name.
- Prefer using **camelCase**.

> Example: **pToolbar** (for a `TPanel`), **sbEditRecord** (for a `TSpeedButton`), **qBands** (for a `TSQLQuery`), etc. 

# Error Handling

## Robust error handling contributes to stability.

- Prefer structured exception handling (`try...except`) over silent failures.
- Log meaningful error messages using the appropriate logging unit.
- Avoid swallowing exceptions unless there's a justified fallback mechanism.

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

- Provide a concise summary of changes.
- Reference related issues (e.g., `Fixes #42`).
- Include screenshots if UI elements were modified.
- Run tests and verify cross-platform builds.

## Review Checklist

Reviewers should verify:

- [x] Adherence to the Style Guide
- [x] Logical correctness and stability
- [x] Functionality as described
- [x] No unnecessary complexity or duplication
- [x] Adequate test coverage, if applicable

## Approval and Merge

- PRs require **at least one approval** from a core contributor.
- Use **Squash and Merge** unless preserving commit history is required.

# Useful Tools and Practices

- **FPDoc**: Use for generating documentation from source comments.
- **Unit Tests**: Add tests for critical modules and bug fixes.
- **Static Analysis**: Use Lazarus tools or external linters to catch common issues early.

# Final Thoughts

This guide is meant to evolve. If you have suggestions or improvements, feel free to open a Wiki edit PR or start a discussion.

Great code isn’t just functional — it’s readable, elegant, and welcoming to the next developer who walks in. Let’s write that kind of code.