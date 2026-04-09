> [!WARNING]
> This page is under review and may contain incorrect information.

This guide walks you through the full build process for the Xolmis Desktop application, including compiling the binary, generating user and code documentation, and organizing the output for release or testing. Whether you're packaging a release or validating a new feature, this page ensures consistency across platforms and contributors.

# Required Tools and Dependencies

Make sure you have the following installed before proceeding:

Component | Description
--- | ---
Lazarus IDE | Required version: ≥ 4.0
Free Pascal | Compiler (FPC ≥ 3.2.2)
FPDoc | For technical documentation
Python 3.x | For MkDocs user guide documentation
MkDocs | For user manual generation
Material for MkDocs | Theme and plugins for MkDocs
Git | Version control
Inno Setup | To build a Windows installer

> [!NOTE]
> Material for MkDocs [announced](https://squidfunk.github.io/mkdocs-material/blog/2025/11/05/zensical/) that will retire it and they will focus on a new tool called [Zensical](https://zensical.org/), a next-gen static site generator. It is compatible with Material for MkDocs and we plan to migrate to Zensical in the future, since the Material for MkDocs will receive critical bug fixes only until November 2026.

# Build Workflow Overview

## Step 1: Compile the Application Binary

Use Lazarus IDE or command line:

```bash
lazbuild --build-mode=Release-Win64 source/Xolmis.lpi
lazbuild --build-mode=Release-MacOS source/Xolmis.lpi
```

This creates an executable (e.g. `xolmis.exe`) in the output folder depending on project settings.

## Step 2: Generate Code Documentation with FPDoc

Run FPDoc to generate the Code Documentation in HTML:

```bash
cd Xolmis\source_docs
fpdoc --project=xolmis_fpdoc_project.xml --package=Xolmis --output=html_docs --format=html
```

> [!NOTE]
> The `fpdoc` command may not be directly accessible. We recommend adding to the **PATH** environment variable the path to the `fpdoc` program. In Windows, it will probably be in the Lazarus directory subfolder `fpc\3.2.2\bin\x86_64-win64`.

## Step 3: Generate the User Guide with MkDocs

Go into the `docs/` folder and build the static site:

```bash
cd Xolmis
mkdocs build
```

The rendered website will be in `site/`.

## Step 4: Organize Final Output

Prepare distribution folder:

```bash
mkdir -p output/bin
mkdir -p output/docs
mkdir -p output/fpdoc

# Copy compiled binary
cp xolmis_desktop.exe output/bin/

# Copy FPDoc files
cp -r output/fpdoc/* output/docs/fpdoc/

# Copy MkDocs user guide
cp -r docs/site/* output/docs/user_guide/
```

Optional: create a zip archive for distribution

```bash
zip -r xolmis_build.zip output/
```

# Platform Compatibility

You can compile Xolmis for:

OS | Lazarus Target
--- | ---
Windows | Win64 (default)
Linux | GTK2 or GTK3
macOS | Cocoa widgetset

Make sure to update project settings (`Project → Project Options → Compiler`) before compiling for other platforms.

# Makefile or Script Option

You may create a `Makefile` or Python `build.py` to automate the whole process. See Automating the Build Process for templates.

# Troubleshooting Tips

- **Missing DLLs**: Check `/bin` folder for dependencies.
- **MkDocs errors**: Run `pip install mkdocs mkdocs-material`
- **FPDoc not found**: Ensure FPC's bin folder is in your PATH
- **Compiler errors**: Open `.lpi` in Lazarus and rebuild manually
