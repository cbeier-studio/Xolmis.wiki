# Requirements

You need to have installed on your computer:

- [Lazarus](https://www.lazarus-ide.org/) 4.0+ (older versions will probably fail)
- [Free Pascal](https://www.freepascal.org/) Compiler (FPC) 3.2+ (installed with Lazarus)

To generate the documentation, you will need also:

- [FPDoc](https://www.freepascal.org/docs-html/fpdoc/fpdoc.html) (installed with Lazarus)
- [Python](https://www.python.org/) 3.8+ with [pip](https://pip.pypa.io/en/stable/)
```bash
python -m ensurepip --upgrade
```
- [MkDocs](https://mkdocs.org/)
```bash
pip install mkdocs
pip install mkdocs-badges
pip install mkdocs-static-i18n
```
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
```bash
pip install mkdocs-material
```

To translate Xolmis, we recommend installing also:

- [Poedit](https://poedit.net/)

To build an installer, you will need:

- [Inno Setup](https://jrsoftware.org/isinfo.php) 6.0+ (for Windows)

## Database libraries

- [**SQLite**](https://sqlite.org/): `sqlite3.dll` 3.43+; provided in the [`bin`](https://github.com/cbeier-studio/Xolmis/tree/main/bin) folder. 

> [!IMPORTANT]
> The `sqlite3.dll` needs to be in the same folder as the executable `Xolmis.exe`.

# Dependencies

Dependencies needed to build the Xolmis from source.

## Comes with FPC/Lazarus

- [**FCL**](https://wiki.freepascal.org/FCL): `FCL` 1.0.1
- [**LCL**](https://wiki.freepascal.org/LCL): `LCL` 4.0+
- [**LazUtils**](https://wiki.freepascal.org/LazUtils): `LazUtils` 1.0
- [**SQLDB**](https://wiki.freepascal.org/SQLdb_Package): `SQLDBLaz` 1.0.2
- [**SDF**](https://wiki.freepascal.org/SDF): `SDFLaz` 0.1.1
- [**SynEdit**](https://wiki.lazarus.freepascal.org/SynEdit): `SynEdit` 1.0, `SynEditDsgn` 1.0
- [**LazDBExport**](https://wiki.freepascal.org/lazdbexport): `lazdbexport` 1.0
- [**Printer4Lazarus**](https://wiki.freepascal.org/Using_the_printer): `Printer4Lazarus` 0.5
- [**LazReport**](https://wiki.freepascal.org/LazReport_Documentation): `lazreport` 1.0, `lr_pdfexport` 0.9, `lr_DialogDesign` 0.3.1
- [**MemDataSet**](https://wiki.freepascal.org/TMemDataset): `MemDSLaz` 2.1

## Online Package Manager

- [**Dynamic Database Controls**](https://github.com/MWASoftware/ibcontrols): `ibcontrols` 1.0.1
- [**HashLib4Pascal**](https://github.com/Xor-el/HashLib4Pascal): `HashLib4PascalPackage` 4.2
- [**TAChart**](https://wiki.lazarus.freepascal.org/TAChart): `TAChartLazarusPkg` 1.0, `TAChartBgra` 1.0
- [**MapViewer**](https://wiki.lazarus.freepascal.org/LazMapViewer): `lazMapViewerPkg` 1.0.2+, `lazmapviewer_bgra` 1.0.2+
- [**BGRA Bitmap**](https://github.com/bgrabitmap/bgrabitmap): `BGRABitmapPack` 11.6.6+
- [**BGRA Controls**](https://github.com/bgrabitmap/bgracontrols): `bgracontrols` 9.0.2+
- [**Virtual Tree View**](https://github.com/blikblum/VirtualTreeView-Lazarus): `laz.virtualtreeview_package` 5.5.3.1
- [**FPSpreadsheet**](https://wiki.lazarus.freepascal.org/FPSpreadsheet): `laz_fpspreadsheetexport_visual` 2.0, `laz_fpspreadsheet_dataset` 2.0
- [**ATFlatControls**](https://github.com/Alexey-T/ATFlatControls): `atflatcontrols_package` 2.3
- **Virtual DB Grid**: `virtualdbgrid_package` 0.1
- [**Unique Instance**](https://wiki.freepascal.org/UniqueInstance): `uniqueinstance_package` 1.1

## Custom packages

- **CBS**: `cbs_pack` 0.2.1; provided in the [components](https://github.com/cbeier-studio/Xolmis/tree/main/components) folder, *needs to be installed manually*.

## Other packages

- [**FPExif**](https://sourceforge.net/p/lazarus-ccr/svn/HEAD/tree/components/fpexif/): `fpexif_pkg` 0.1; provided in the [components](https://github.com/cbeier-studio/Xolmis/tree/main/components) folder, *needs to be installed manually*.
- [**MetaDarkStyle**](https://github.com/zamtmn/metadarkstyle): `metadarkstyle` 0.9+ **Windows only**; provided in the [source/metadarkstyle](https://github.com/cbeier-studio/Xolmis/tree/main/source/metadarkstyle) folder, *do not need to be installed*.
- [**Pixie HTML Rendering Engine**](https://gitlab.com/retrofoxed/pixie): `Pixie.Package.Lazarus` 1.0; *needs to be installed manually*.
