Dependencies needed to build the Xolmis from source.

## Comes with FPC/Lazarus

- **FCL**: `FCL` 1.0.1
- **LCL**: `LCL` 3.0.0.2
- **LazUtils**: `LazUtils` 1.0
- **SQLDB**: `SQLDBLaz` 1.0.2
- **SDF**: `SDFLaz` 0.1.1
- **SynEdit**: `SynEdit` 1.0, `SynEditDsgn` 1.0

## Online Package Manager

- **HtmlViewer**: `FrameViewer09` 11.8
- **IBX**: `ibcontrols` 2.5.0.9999, `dclibx` 2.5.0.9999
- **DCPCrypt**: `dcpcrypt` 2.0.4.2
- **TAChart**: `TAChartLazarusPkg` 1.0
- **MapViewer**: `lazMapViewerPkg` 0.2.4
- **BGRA Bitmap**: `BGRABitmapPack` 11.5.6+
- **BGRA Controls**: `bgracontrols` 7.7
- **Virtual Tree View**: `laz.virtualtreeview_package` 5.5.3.1
- **LazUpdate**: `lazupdate` 0.3.8
- **ATFlatControls**¹: `atflatcontrols_package` 2.1
- **Virtual DB Grid**²: `virtualdbgrid_package` 0.1
- **RX**²: `rxnew` 3.4.1.234

¹ Modifications in `atTabs.pas`:
- Comment the first 3 lines in the `GetTabBgColor_Active` function:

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

- Comment the first 3 lines in the `GetTabXColors` procedure:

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

## Custom packages

- **CBS**: `cbs_pack` 0.1; provided in the `components` folder, needs to be installed manually.

## Other packages

- **FPExif**: `fpexif_pkg` 0.1; needs to be downloaded from [Lazarus Code and Component Repository](https://sourceforge.net/p/lazarus-ccr/svn/HEAD/tree/components/fpexif/) and installed manually.

## Database libraries

- **SQLite**: `sqlite3.dll` 3.43+; provided in the `bin` folder, needs to be in the executable folder.
