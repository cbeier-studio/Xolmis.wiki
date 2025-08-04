> [!WARNING]
> This page is under review and may contain incorrect information.

The Xolmis Desktop application is designed for clarity, maintainability, and extensibility. Built using Free Pascal and the Lazarus IDE, the codebase is modular by design, allowing researchers and developers to easily add features or fix bugs without breaking unrelated functionality.

# Folder structure

## Top-level Folder Structure

- **bin**: Dynamic link libraries (DLLs) used at runtime.
- **components**: Custom Lazarus components developed or adapted for Xolmis.
- **docs**: Source files for generating the user guide and manuals.
- **languages**: Internationalization files — translation resources for UI.
- **reports**: Report templates for exporting structured summaries or statistics.
- **resources**: Miscellaneous supporting files such as icons, sounds, and config snippets.
- **source**: Source files of Xolmis.
- **source_docs**: FPDoc-compatible documentation for internal units.

## Main Source Folder

All core logic and GUI functionality resides inside the `/source` folder, segmented into specific technical domains:

- **data**: Database schemas, SQL helpers, and persistent storage logic.
- **data modules**: All data module units.
- **dialogs**: Generic and custom dialog units for auxiliary tasks (e.g., confirmation, selection).
- **edit_dialogs**: Dialogs specifically designed for creating and editing records.
- **models**: ORM-style classes representing database entities and encapsulating business logic.
- **screens**: Main application forms — includes navigation, dashboard, and tabbed data views.
- **utils**: Shared libraries: converters, validators, enums, constants, and system tools.

The Lazarus `.lpi` and `.lpr` project files reside in the root directory, referencing necessary units for compilation.

# Core Concepts

The Xolmis codebase adheres to several important architectural ideas:

- **Strong Typing with Custom Enums**: Domain entities are mapped to `TTableType` enums for safe internal referencing.
- **Object-Oriented Design**: Each module encapsulates data handling, UI, and validation logic using class structures.
- **Loose Coupling, High Cohesion**: Modules interact via well-defined interfaces and event systems.

# Key Modules Breakdown

Here’s a snapshot of several key domain modules and their structure:

Module Name | Purpose
--- | ---
Gazetteer | Manage toponyms data
Sampling plots | Manage sampling plots or net stations and permanent nets data
Institutions | Store institutions data
Researchers | Store people data
Projects | Manage projects data, goals, chronogram, budgets, and expenses
Permits | Store legal and institutional permit info
Taxa | Store the ornithological taxonomy (read only)
Botanical taxa | Manage the botanical taxonomy
Methods | Store sampling methods info
Expeditions | Store fieldwork expeditions info
Surveys | Manage surveys, mist nets, weather log, and vegetation data
Sightings | Manage bird sightings data
Specimens | Manage collected samples data
Bands | Manage the bird bands stock (CEMAVE/Brazil)
Individuals | Store individual birds' info
Captures | Store bird captures and measurements data
Feathers | Handle feather samples and traits
Nests | Track nesting data and related entries, including nest revisions and eggs
Media | Associate photos, sound, and documents

Each module includes:

- A **data controller** class (`T[Entity]`)
- A **form/unit** for user interface interaction
- Validation routines and mapping helpers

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
- Utility methods and enums accessible via `models/model_*.pp`

This keeps cross-module logic minimal and ensures easy debugging and scaling.

# Utilities and Helpers

Common functions live in the `/utils` directory:

- `utils_global.pp`: Global variables, enums and classes
- `utils_autoupdate.pp`: Xolmis autoupdate methods
- `utils_backup.pp`: Backup and restore routines
- `utils_conversions.pp`: Functions to convert strings, date and time, numerals etc.
- `utils_debug.pp`: Utilities to debug Xolmis
- `utils_dialogs.pp`: Methods to call many types of dialogs
- `utils_editdialogs.pp`: Methods to call edit dialogs
- `utils_finddialogs.pp`: Methods to call find dialogs
- `utils_fullnames.pp`: Functions to create full names for many types of records
- `utils_gis.pp`: Utilities for geographical coordinates, mostly conversions
- `utils_graphics.pp`: Utilities for graphical user interface
- `utils_locale.pp`: Library of resource strings that can be translated
- `utils_math.pp`: Mathematical and statistical methods
- `utils_permissions.pp`: Deal with user permissions
- `utils_print.pp`: Utilities for printing
- `utils_system.pp`: Operating system routines
- `utils_themes.pp`: Colors and theming
- `utils_validations.pp`: Field-level and logical validation utilities

These files are lightweight and reused across modules, promoting DRY principles.

# Next Steps for Developers

- **Explore the Modules Directory**: Start with one module — e.g., `modSpecimen_` — to learn the architecture.
- **Review Shared Schemas**: See how entities are represented consistently across UI, database, and export layers.
- **Extend a Module**: Try adding a new field or validator to a domain table and observe how changes propagate.
