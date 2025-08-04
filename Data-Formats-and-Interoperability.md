> [!WARNING]
> This page is under review and may contain incorrect information.

Xolmis Desktop is designed to manage and exchange ornithological data in ways that are efficient, consistent, and interoperable with broader scientific ecosystems. The application supports multiple file formats tailored to fieldwork, data analysis, institutional compliance, and integration with biodiversity repositories.

This page details the supported formats, their use cases, internal structures, and plans for future integrations.

# Supported Formats

Format | Purpose | Export Targets / Usage
--- | --- | ---
`.xolmis` | Internal format for full record exchange | Sync between desktop and mobile apps
`.csv` / `.tsv` | Tabular export of flat data | Spreadsheet tools (Excel, LibreOffice, R)
`.json` | Structured record trees | Data sync with Xolmis Mobile and external services
`.xml` | Metadata, technical documentation | FPDoc, interoperability metadata
Darwin Core | Standardized biodiversity schema | Repositories like GBIF, SiBBr, or institutional archives
`.kml` | Geospatial mapping | Google Earth, GIS software
`.pdf` | Print-friendly exports | Reports, permits, summaries

# Internal Data Semantics

All exported formats are based on structured entities — such as specimens, sightings, individuals, permits — using formal schemas mapped through Pascal record types and enumerations (`TTableType`, `TXolmisRecord`, etc.).

Each record includes:

- Unique identifiers (`Id`, `Guid`)
- Timestamps (`InsertDate`, `UpdateDate`)
- Flags (`Marked`, `Exported`, `Active`)
- Taxonomic hierarchy (`TCustomTaxon`)
- Site hierarchy (`TSiteHierarchy`)

Fields are normalized and made consistent across modules to ensure safe transformation into external formats.

# Sync with Xolmis Mobile

Xolmis Desktop and Xolmis Mobile exchange data via:

- `.xolmis` files: compressed JSON bundles using internal schemas
- Field mappings: aligned taxonomic and geospatial references
- Conflict resolution: implemented via timestamps and record flags

This allows users to collect observations offline in the field and later merge them seamlessly into the desktop database.

# Interoperability Standards

## Darwin Core (DwC)

Xolmis exports data using Darwin Core terms for integration with biodiversity databases:

Darwin Core Term | Source Field in Xolmis
--- | ---
`scientificName` | `FormattedName` / `FullName`
`eventDate` | `InsertDate`
`locationID` | `SiteHierarchy.MunicipalityId`
`occurrenceID` | `Guid`
`recordedBy` | `UserInserted` / contributor details

Export routines are modular, and mappings are maintained in `utils/converters_dwcore.pas` for future extensibility.

## EML (Ecological Metadata Language)

Planned support for exporting collection metadata in XML format to describe datasets, methods, and sampling events.

# Geospatial Exports

KML exports are generated to visualize sightings, specimens, or expeditions geographically:

- Uses coordinates (latitude/longitude) stored in records
- Includes labels (taxon name, date, project)
- Optional grouping by project or expedition

These files can be opened in Google Earth, QGIS, or shared via email for field coordination.

# Export Process

Users can export data via:

- Batch export for multiple records
- Configuration of delimiters, encoding, and field sets
- Selection of destination format (`CSV`, `JSON`, `KML`, `DwC`)

Export logic is abstracted in `data/cbs_export.pp` units, promoting reuse and standard compliance.

# Technical Notes

- All exports handle UTF-8 encoding to support multilingual datasets.
- GUID-based identifiers enable cross-reference and deduplication.
- Date/time formats follow ISO 8601 for compatibility (`YYYY-MM-DD`).

# Future Integrations

Upcoming features include:

- Direct submission to GBIF or SiBBr via API
- RDF and linked data support for semantic web compatibility
- Import routines for Darwin Core Archive (DwC-A) packages
- Versioned `.xolmis` bundles with checksums and signatures

# Developer References

To contribute to format logic or interoperability features:

- See `source/data/cbs_export.pp` and `source/data/cbs_import.pp`
- Check record definitions in `source/models` 
- Follow transformation patterns using centralized mapping helpers
