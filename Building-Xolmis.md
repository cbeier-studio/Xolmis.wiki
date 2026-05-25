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
[Xolmis Taxonomy Editor](https://github.com/cbeier-studio/Xolmis_Tools/tree/main/taxonomy_editor) | To generate data resources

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

## Step 4: Generate Data Resources

Use **Xolmis Taxonomy Editor** from [Xolmis Tools](https://github.com/cbeier-studio/Xolmis_Tools) to generate the data resource files needed for user database creation. These files are in the `resources` folder, but if you need to update them, this tool will make it easy. The resources and the steps to generate them are as follows:

- `zoo_taxa_seed.jsonl`: This file fills the `zoo_taxa` table in a newly created Xolmis database. Just head to the **Taxa** page, click **Export**, and choose **Xolmis Desktop complete taxonomy**.
- `taxon_ranks_XX-XX.jsonl`: For each supported language (with `XX-XX` as the language code, like `pt-BR`), there will be a file to populate the `taxon_ranks` table when setting up a new database in Xolmis. Just head to the **Taxon Ranks** page, click **Export**, and select **Taxon ranks list**.
- `methods_XX-XX.jsonl`: For each supported language (with `XX-XX` as the language code, like `pt-BR`), there will be a file to populate the `methods` table in a newly created Xolmis database. Just head to the **Methods** page, click **Export**, and select **Methods list**.

> [!IMPORTANT]
> Remember to copy the generated files to the `resources` folder.

## Step 5: Packaging

Xolmis distribution packages are created individually for each platform.

### Windows

Use the **Inno Setup Compiler** to generate a Windows installer.

```bash
cd xolmis
iscc "xolmis-setup.iss"
```

### MacOS

> Not implemented yet.

# Troubleshooting Tips

- **Missing DLLs**: Check `/bin` folder for dependencies.
- **MkDocs errors**: Run `pip install mkdocs mkdocs-material`
- **FPDoc not found**: Ensure FPC's bin folder is in your PATH
- **Compiler errors**: Open `.lpi` in Lazarus and rebuild manually
