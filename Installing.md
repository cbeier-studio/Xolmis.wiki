# Using an installer

## Windows

1. Download the installer from the Releases page.
2. Run the installer and follow the instructions shown.
3. Before running Xolmis, see First steps.

## Linux

> [!NOTE]
> Not yet available. 

## MacOS

> [!NOTE]
> Not yet available. 

# Building from source

Clone the Xolmis repository or download its source code.

## Folder structure

- **bin**: DLL libraries needed by Xolmis.
- **components**: Custom components needed by Xolmis.
- **docs**: Documentation source files.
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

## Requirements

You need to have installed on your computer:

- [Lazarus](https://www.lazarus-ide.org/) 4.0+ (older versions will probably fail).
- [Free Pascal](https://www.freepascal.org/) Compiler (FPC) 3.2+ (installed with Lazarus).

To generate the documentation, you will need also:

- [MkDocs](https://mkdocs.org/) (needs Python and pip installed)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) (needs Python and pip installed)

### Database libraries

- [**SQLite**](https://sqlite.org/): `sqlite3.dll` 3.43+; provided in the [`bin`](https://github.com/cbeier-studio/Xolmis/tree/main/bin) folder. 

> [!IMPORTANT]
> The `sqlite3.dll` needs to be in the same folder as the executable `Xolmis.exe`.

## Dependencies

Dependencies needed to build the Xolmis from source.

### Comes with FPC/Lazarus

- [**FCL**](https://wiki.freepascal.org/FCL): `FCL` 1.0.1
- [**LCL**](https://wiki.freepascal.org/LCL): `LCL` 3.0.0.2
- [**LazUtils**](https://wiki.freepascal.org/LazUtils): `LazUtils` 1.0
- [**SQLDB**](https://wiki.freepascal.org/SQLdb_Package): `SQLDBLaz` 1.0.2
- [**SDF**](https://wiki.freepascal.org/SDF): `SDFLaz` 0.1.1
- [**SynEdit**](https://wiki.lazarus.freepascal.org/SynEdit): `SynEdit` 1.0, `SynEditDsgn` 1.0
- [**LazDBExport**](https://wiki.freepascal.org/lazdbexport): `lazdbexport` 1.0
- [**Printer4Lazarus**](https://wiki.freepascal.org/Using_the_printer): `Printer4Lazarus` 0.5
- [**LazReport**](https://wiki.freepascal.org/LazReport_Documentation): `lazreport` 1.0, `lr_pdfexport` 0.9, `lr_DialogDesign` 0.3.1
- [**MemDataSet**](https://wiki.freepascal.org/TMemDataset): `MemDSLaz` 2.1

### Online Package Manager

- [**HtmlViewer**](https://github.com/BerndGabriel/HtmlViewer): `FrameViewer09` 11.8
- [**Dynamic Database Controls**](https://github.com/MWASoftware/ibcontrols): `ibcontrols` 1.0.1
- [**DCPCrypt**](https://wiki.lazarus.freepascal.org/DCPcrypt): `dcpcrypt` 2.0.4.2
- [**TAChart**](https://wiki.lazarus.freepascal.org/TAChart): `TAChartLazarusPkg` 1.0, `TAChartBgra` 1.0
- [**MapViewer**](https://wiki.lazarus.freepascal.org/LazMapViewer): `lazMapViewerPkg` 0.2.4+, `lazmapviewer_bgra` 0.2.4+
- [**BGRA Bitmap**](https://github.com/bgrabitmap/bgrabitmap): `BGRABitmapPack` 11.5.6+
- [**BGRA Controls**](https://github.com/bgrabitmap/bgracontrols): `bgracontrols` 7.7+
- [**Virtual Tree View**](https://github.com/blikblum/VirtualTreeView-Lazarus): `laz.virtualtreeview_package` 5.5.3.1
- [**FPSpreadsheet**](https://wiki.lazarus.freepascal.org/FPSpreadsheet): `laz_fpspreadsheetexport_visual` 1.16, `laz_fpspreadsheet_dataset` 1.16
- [**ATFlatControls**](https://github.com/Alexey-T/ATFlatControls): `atflatcontrols_package` 2.1
- **DragDrop**: `DragDropLazarus` 5.2 
- **Virtual DB Grid**: `virtualdbgrid_package` 0.1
- [**Unique Instance**](https://wiki.freepascal.org/UniqueInstance): `uniqueinstance_package` 1.1
- [**MetaDarkStyle**](https://github.com/zamtmn/metadarkstyle): `metadarkstyle` 0.9+ **Windows only**

### Custom packages

- **CBS**: `cbs_pack` 0.2.1; provided in the [components](https://github.com/cbeier-studio/Xolmis/tree/main/components) folder, needs to be installed manually.

### Other packages

- [**FPExif**](https://sourceforge.net/p/lazarus-ccr/svn/HEAD/tree/components/fpexif/): `fpexif_pkg` 0.1; provided in the [components](https://github.com/cbeier-studio/Xolmis/tree/main/components) folder, needs to be installed manually.

