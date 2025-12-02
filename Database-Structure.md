Xolmis Desktop uses a local **SQLite** database with carefully normalized tables and strong referential integrity to support ornithological observations, specimens, and fieldwork metadata. The schema reflects taxonomic hierarchies, expedition logistics, and record-level attributes — ensuring flexibility, performance, and scientific rigor.

## System Database Schema Overview

The **system database** stores application settings and anonymous usage data. On Windows, it is located at: `%LOCALAPPDATA%\Xolmis\systemdb.sqlite3`

### `connections` Table

The `connections` table stores configuration details for all user databases that the application can connect to. This enables Xolmis to manage multiple data sources.

**Columns:**

- `connection_id`: `INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL`
- `connection_name`: `VARCHAR(40) NOT NULL UNIQUE COLLATE NOCASE`
- `database_type`: `INTEGER` (enumerated DBMS type: SQLite, PostgreSQL, Firebird, etc.)
- `database_server`: `VARCHAR(30)` (server hostname/address)
- `database_port`: `INTEGER` (server port)
- `database_name`: `VARCHAR(200) NOT NULL` (path or instance name)
- `user_name`: `VARCHAR(20)` (authentication username)
- `user_password`: `TEXT` (authentication password — should ideally be encrypted/hashed)
- `last_backup`: `DATETIME` (timestamp of last backup)
- `insert_date`: `DATETIME` (record creation timestamp)
- `update_date`: `DATETIME` (last modification timestamp)

**Indexing:**

- `idx_connection_name`: `UNIQUE INDEX` on `connection_name` with `COLLATE NOCASE`.

## User Database Schema Overview

Users can create multiple databases, all sharing the same schema. The schema is organized around **core entities** with extensive use of **foreign keys** (`ON UPDATE CASCADE`, `ON DELETE CASCADE` or `SET NULL`) to ensure referential integrity.

### Core Entities

- `zoo_taxa`, `botanic_taxa`: Taxonomic hierarchies for zoological and botanical records.
- `people`: Researchers, observers, banders.
- `institutions`: Organizations supporting projects.
- `gazetteer`: Geographical hierarchy (sites, municipalities, states, countries).
- `projects`: Research projects with goals, budgets, and team members.
- `permits`: Research authorizations linked to projects.

### Fieldwork & Biological Records

- `surveys`: Field surveys with date, time, location, weather, vegetation.
- `captures`: Detailed capture records (measurements, banding, samples).
- `sightings`: Observations without capture (counts, breeding status).
- `nests`: Nest records with location and attributes.
- `nest_revisions`: Changes to nest records over time.
- `eggs`: Egg records linked to nests and individuals.
- `specimens`: Biological specimens and preparations.
- `individuals`: Organisms tracked with identifiers.
- `feathers`: Feather sampling records.

### Media Tables

- `images`, `audio_library`, `videos`, `documents`: Metadata and BLOBs for multimedia attachments. Linked via `TMediaAttachment` foreign keys to biological and administrative records.

### Auditing & History

- `record_history`: Tracks insertions, updates, deletions, restorations, including user and old/new values.
- `record_verifications`: Tracks verification status of records.

The schema includes mechanisms for maintaining data integrity and providing an audit trail:

- `user_inserted`, `user_updated`: Most tables include these columns to track which user created or last modified a record.
- `insert_date`, `update date`: Timestamp columns record when records were created and last updated.
- `exported_status`, `marked_status`, `active_status`: Boolean flags are used for managing record states, such as whether a record has been exported, marked for special attention, or is actively in use.

## Schema Features

- **Primary Keys**: `INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL`
- **Foreign Keys**: Extensive use of `REFERENCES` with cascading updates/deletes.
- **Data Types**: `INTEGER`, `VARCHAR`, `CHAR`, `TEXT`, `REAL`, `DATE`, `TIME`, `DATETIME`, `BOOLEAN`, `BLOB`.
- **Default Values**: e.g., `active_status BOOLEAN DEFAULT (1)`
- **Indexes**: Case-insensitive (`COLLATE NOCASE`) for performance.
- **Views**: Predefined queries for analytics:
  - `get_average_expedition_duration`
  - `get_bands_leftover`, `get_bands_running_out`
  - `get_expired_permits`
  - `get_last_lifers`
  - `get_last_surveys`
  - `get_next_birthdays`

> [!NOTE]  
> SQLite supports only a few native data types (`NULL`, `TEXT`, `INTEGER`, `REAL`, `BLOB`), but accepts aliases. Xolmis uses `DATE`, `TIME`, `DATETIME`, `CHAR`, `VARCHAR`, and `BOOLEAN` for compatibility with Lazarus.

## ERD Overview (Simplified)

```mermaid
erDiagram
  zoo_taxa ||--o{ individuals : "taxon_id"
  zoo_taxa ||--o{ captures : "taxon_id"
  zoo_taxa ||--o{ sightings : "taxon_id"
  zoo_taxa ||--o{ nests : "taxon_id"
  zoo_taxa ||--o{ eggs : "taxon_id"
  zoo_taxa ||--o{ specimens : "taxon_id"
  botanic_taxa ||--o{ nests : "support_plant_id"
  individuals ||--o{ captures : "individual_id"
  individuals ||--o{ feathers : "individual_id"
  individuals ||--o{ sightings : "individual_id"
  individuals ||--o{ specimens : "individual_id"
  nests ||--o{ eggs : "nest_id"
  nests ||--o{ nest_revisions : "nest_id"
  surveys ||--o{ sightings : "survey_id"
  surveys ||--o{ captures : "survey_id"
  projects ||--o{ expeditions : "project_id"
  projects ||--o{ surveys : "project_id"
  projects ||--o{ nests : "project_id"
  expeditions ||--o{ surveys : "expedition_id"
  gazetteer ||--o{ sampling_plots : "locality_id"
  gazetteer ||--o{ surveys : "locality_id"
  gazetteer ||--o{ sightings : "locality_id"
  gazetteer ||--o{ captures : "locality_id"
  gazetteer ||--o{ nests : "locality_id"
  gazetteer ||--o{ specimens : "locality_id"
  sampling_plots ||--o{ surveys : "sampling_plot_id"
  sampling_plots ||--o{ captures : "net_station_id"
  images }o--|| individuals : "individual_id"
  images }o--|| zoo_taxa : "taxon_id"
  images }o--|| captures : "capture_id"
  images }o--|| nests : "nest_id"
  images }o--|| sightings : "sighting_id"
```
