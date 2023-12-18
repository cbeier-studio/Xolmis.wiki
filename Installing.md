# Using an installer

> [!NOTE]
> Not yet available. 

# Building from source

Clone the Xolmis repository or download its source code.

## Folder structure

- **bin**: DLL libraries needed by Xolmis.
- **components**: Custom components needed by Xolmis.
- **languages**: Files to translate Xolmis UI.
- **source**: Source files of Xolmis.
  - **dialogs**: All kinds of custom dialogs.
  - **edit_dialogs**: Dialogs for record editing.
  - **types**: Library files with methods and variables used throughout Xolmis source.
- **source_docs**: Source documentation files.

## Requirements

You need to have installed on your computer:

- [Lazarus](https://www.lazarus-ide.org/) 3.0+ (older versions will probably fail).
- [Free Pascal](https://www.freepascal.org/) Compiler (FPC) 3.2+ (installed with Lazarus).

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

### Online Package Manager

- [**HtmlViewer**](https://github.com/BerndGabriel/HtmlViewer): `FrameViewer09` 11.8
- [**IBX**](http://www.mwasoftware.co.uk/ibx): `ibcontrols` 2.5.0.9999, `dclibx` 2.5.0.9999
- [**DCPCrypt**](https://wiki.lazarus.freepascal.org/DCPcrypt): `dcpcrypt` 2.0.4.2
- [**TAChart**](https://wiki.lazarus.freepascal.org/TAChart): `TAChartLazarusPkg` 1.0
- [**MapViewer**](https://wiki.lazarus.freepascal.org/LazMapViewer): `lazMapViewerPkg` 0.2.4
- [**BGRA Bitmap**](https://github.com/bgrabitmap/bgrabitmap): `BGRABitmapPack` 11.5.6+
- [**BGRA Controls**](https://github.com/bgrabitmap/bgracontrols): `bgracontrols` 7.7
- [**Virtual Tree View**](https://github.com/blikblum/VirtualTreeView-Lazarus): `laz.virtualtreeview_package` 5.5.3.1
- [**LazUpdate**](https://wiki.freepascal.org/LazAutoUpdater): `lazupdate` 0.3.8
- [**ATFlatControls**](https://github.com/Alexey-T/ATFlatControls)¹: `atflatcontrols_package` 2.1
- **Virtual DB Grid**²: `virtualdbgrid_package` 0.1
- [**RX**](https://wiki.freepascal.org/RXfpc)²: `rxnew` 3.4.1.234

¹ Modifications in `atTabs.pas`:
1. Comment the first 3 lines in the `GetTabBgColor_Active` function:

```pascal
function TATTabs.GetTabBgColor_Active(AIndex: integer): TColor;
var
  Data: TATTabData;
begin
  //if GetTabFlatEffective(AIndex) then
  // Result:= FColorBg
  //else
  Result:= FColorTabActive;

  ...
end;
```

2. Comment the first 3 lines in the `GetTabXColors` procedure:

```pascal
procedure TATTabs.GetTabXColors(AIndex: integer; AMouseOverX: boolean;
  out AColorXBg, AColorXBorder, AColorXMark: TColor);
begin
  //if GetTabFlatEffective(AIndex) then
  // AColorXBg:= FColorBg
  //else
  AColorXBg:= FColorCloseBg;

  ...
end;
```

² Planned to be replaced.

### Custom packages

- **CBS**: `cbs_pack` 0.1; provided in the [components](https://github.com/cbeier-studio/Xolmis/tree/main/components) folder, needs to be installed manually.

### Other packages

- [**FPExif**](https://sourceforge.net/p/lazarus-ccr/svn/HEAD/tree/components/fpexif/): `fpexif_pkg` 0.1; needs to be downloaded from Lazarus Code and Component Repository and installed manually.

