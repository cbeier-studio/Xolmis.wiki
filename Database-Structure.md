> [!WARNING]
> This page is under review and may contain incorrect information.

Xolmis Desktop uses a local SQLite database with carefully normalized tables and strong referential integrity to support biological observations, specimens, and fieldwork metadata. The schema reflects taxonomic hierarchies, expedition logistics, and record-level attributes — ensuring flexibility, performance, and scientific rigor.

# System Database Schema Overview

This is an internal database that stores settings and anonymous usage data. It is in the path `%LOCALAPPDATA%\Xolmis\systemdb.sqlite3` (Windows).

## `connections` Table

The `connections` table is a vital component of the Xolmis system's internal database. It stores the configuration details for all database connections that the application can use. This allows Xolmis to connect to various user databases, providing flexibility and enabling different data sources.

### Column Descriptions

- `connection_id`: An `INTEGER` serving as the primary key. It's `UNIQUE`, `NOT NULL`, and `AUTOINCREMENT` for automatic ID generation.
- `connection_name`: A `VARCHAR (40)` storing a unique and descriptive name for each connection. This field is `NOT NULL` and has a `UNIQUE` index (`idx_connection_name`) for case-insensitive lookup.
- `database_type`: An `INTEGER` representing an enumerated type for the database management system (e.g., SQLite, Firebird, etc.).
- `database_server`: A `VARCHAR (30)` for the server address or hostname if applicable (e.g., for remote databases).
- `database_port`: An `INTEGER` for the port number used to connect to the database server.
- `database_name`: A `VARCHAR (200)` storing the name or path of the database file/instance. This field is `NOT NULL`.
- `user_name`: A `VARCHAR (20)` for the username used to authenticate with the database.
- `user_password`: A `TEXT` field for the password associated with the database user. It's important to note that storing passwords in plain text is generally not recommended; ideally, this would be encrypted or hashed.
- `last_backup`: A `DATETIME` field to record the timestamp of the last successful backup for this connection's database.
- `insert_date`: A `DATETIME` field that automatically records the timestamp when the connection record was first created.
- `update date`: A `DATETIME` field that automatically records the timestamp of the last modification to the connection record.

> [!NOTE]
> SQLite databases have just a few data types: `NULL`, `TEXT`, `INTEGER`, `REAL`, and `BLOB`. But it accepts other data type names, that we use to Lazarus recognize the correct field types. We also use this data types: `DATE`, `TIME`, `DATETIME`, `CHAR`, `VARCHAR`, and `BOOLEAN`.

### Indexing

- `idx_connection_name`: A `UNIQUE INDEX` on the `connection_name` column, with `COLLATE NOCASE`. This ensures that connection names are unique regardless of case (e.g., "MyDatabase" and "mydatabase" are considered the same) and provides fast lookups by name.

# User Database Schema Overview

Users can create as many databases as they want. Each database has the same schema.

## Core Entities and Relationships

The database is structured around several key entities, with relationships established through foreign keys. Here are some of the central tables:

- `zoo_taxa` and `botanic_taxa`: These tables store taxonomic information for zoological and botanical entries, respectively. They are central to classifying all biological records.
- `people`: Contains details about individuals involved in projects, such as researchers, observers, and banders.
- `institutions`: Stores information about organizations collaborating with or supporting projects.
- `gazetteer`: Manages geographical locations, including sites, municipalities, states, and countries.
- `projects`: Defines research projects, including their goals, budgets, and team members.
- `surveys`: Records details of field surveys, including date, time, location, and environmental conditions.
- `captures`: Detailed records of animal captures, including measurements, banding information, and biological samples.
- `sightings`: Records observations of animals without capture, including tally counts and breeding status.
- `nests`: Stores information about nests, including their location, dimensions, and associated plant species.
- `specimens`: Manages data related to collected biological specimens.
- `audio_library` and `images`: Store metadata and links to multimedia files associated with various records.
- `record_history`: A crucial table for auditing, tracking changes (insertions, updates, deletions, restorations) to records across various tables, including the user who made the change and the old/new values.

## Key Features of the Schema

- **Primary Keys and Auto-increment**: Most tables use `INTEGER PRIMARY KEY AUTOINCREMENT UNIQUE NOT NULL` for their primary keys, ensuring unique identification and automatic generation of IDs.
- **Foreign Keys**: Extensive use of `REFERENCES` clauses with `ON UPDATE CASCADE` and `ON DELETE CASCADE` (or `SET NULL`) ensures referential integrity across related tables.
- **Data Types**: A variety of data types are used, including `INTEGER`, `VARCHAR`, `TEXT`, `REAL` (for floating-point numbers), `DATE`, `TIME`, `DATETIME`, and `BOOLEAN`.
- **Default Values**: Many columns have `DEFAULT` values, simplifying data entry and ensuring consistency (e.g., `active_status BOOLEAN DEFAULT (1)`).
- **Indexes**: Numerous CREATE INDEX statements are present, indicating an emphasis on query performance for frequently accessed columns, especially those used in `WHERE` clauses and `ORDER BY` operations. Indexes are often defined with `COLLATE NOCASE` for case-insensitive string comparisons.
- **Views**: Several `CREATE VIEW` statements are included, providing pre-defined queries for common analytical needs, such as:
  - `get_average_expedition_duration`: Calculates the average duration of expeditions.
  - `get_bands_leftover` and `get_bands_running_out`: Provide insights into band inventory.
  - `get_expired_permits`: Lists permits nearing expiration.
  - `get_last_lifers`: Identifies the most recent "lifer" (first-time observed) taxa.
  - `get_last_surveys`: Shows recent survey activities.
  - `get_next_birthdays`: Helps track upcoming birthdays of people in the database.

## Data Integrity and Auditing

The schema includes mechanisms for maintaining data integrity and providing an audit trail:

- `user_inserted`, `user_updated`: Most tables include these columns to track which user created or last modified a record.
- `insert_date`, `update date`: Timestamp columns record when records were created and last updated.
- `exported_status`, `marked_status`, `active_status`: Boolean flags are used for managing record states, such as whether a record has been exported, marked for special attention, or is actively in use.
- `record_verifications`: This table is designed to track the verification status of records across different tables, including who verified them and when.

