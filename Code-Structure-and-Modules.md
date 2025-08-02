The Xolmis Desktop application is designed for clarity, maintainability, and extensibility. Built using Free Pascal and the Lazarus IDE, the codebase is modular by design, allowing researchers and developers to easily add features or fix bugs without breaking unrelated functionality.

# Folder structure

The top-level folder structure includes:

- **bin**: DLL libraries needed by Xolmis.
- **components**: Custom components needed by Xolmis.
- **docs**: User guide source files.
- **languages**: Files to translate Xolmis UI.
- **reports**: Report templates.
- **resources**: Other files needed.
- **source**: Source files of Xolmis.
  - **data**: Database related libraries.
  - **data_modules**: All data module units.
  - **dialogs**: All kinds of custom dialogs.
  - **edit_dialogs**: Dialogs for record editing.
  - **models**: ORM classes.
  - **screens**: Main forms.
  - **utils**: Other libraries.
- **source_docs**: Source documentation files.

The Lazarus `.lpi` and `.lpr` project files reside in the root directory, referencing necessary units for compilation.

# Core Concepts

The Xolmis codebase adheres to several important architectural ideas:

- **Strong Typing with Custom Enums**: Domain entities are mapped to `TTableType` enums for safe internal referencing.
- **Object-Oriented Design**: Each module encapsulates data handling, UI, and validation logic using class structures.
- **Loose Coupling, High Cohesion**: Modules interact via well-defined interfaces and event systems.

# Key Modules Breakdown

Here’s a snapshot of several key domain modules and their structure:

Module Name | Purpose | File Prefix
--- | --- | ---
SpecimenModule | Manage individual specimen records | `modSpecimen_`
FeatherModule | Handle feather samples and traits | `modFeather_`
NestModule | Track nesting data and related entries | `modNest_`
PermitModule | Store legal and institutional permit info | `modPermit_`
GazetteerModule | Manage geospatial locality data | `modGazetteer_`
MediaModule | Associate photos, sound, and notes | `modMedia_`

Each module includes:

- A **data controller** class (`T[Entity]Manager`)
- A **form/unit** for user interface interaction
- Validation routines and mapping helpers
- Table schema definitions stored in `/db`

# UI and Form Architecture

The interface follows a consistent layout using native Lazarus components:

- **Main Form**: Navigation bar, view panels, and modal dialogs
- **Entity Forms**: Pop-up windows for record creation and editing
- **Viewer Panels**: Modular panels for data browsing with filters and tabbed views

Each form is built around **event-driven patterns**, triggering callbacks to modules via observer patterns where applicable.

# Module Interactions

Modules communicate through:

- Centralized data bus for shared records (such as user identity, project config)
- Schema definitions used across forms and exporters
- Utility methods and enums accessible via `utils/Constants.pas` and `utils/Converters.pas`

This keeps cross-module logic minimal and ensures easy debugging and scaling.

# Utilities and Helpers

Common functions live in the `/utils` directory:

- `DateUtils.pas`: Parsing and formatting regional date/time formats
- `Validation.pas`: Field-level and logical validation utilities
- `Converters.pas`: Export-compatible format converters
- `Constants.pas`: Enum mappings and internal identifiers

These files are lightweight and reused across modules, promoting DRY principles.

# Next Steps for Developers

- **Explore the Modules Directory**: Start with one module — e.g., `modSpecimen_` — to learn the architecture.
- **Review Shared Schemas**: See how entities are represented consistently across UI, database, and export layers.
- **Extend a Module**: Try adding a new field or validator to a domain table and observe how changes propagate.
