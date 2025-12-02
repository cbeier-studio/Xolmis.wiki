> [!WARNING]
> This page is under review and may contain incorrect information.

The **Xolmis** project uses **FPDoc** (Free Pascal Documentation Tool) to generate technical documentation directly from source code comments. This ensures that the documentation is always aligned with the codebase and provides developers with a reliable reference.

## What is FPDoc?

FPDoc is the standard documentation system for **Free Pascal** and **Lazarus**.
It extracts structured comments from Pascal source files and produces documentation in formats such as HTML, CHM, or LaTeX.
In Xolmis, FPDoc is used to document:

- Units (e.g., `data_blobs`, `models_media`)
- Classes (e.g., `TImageData`, `TImageRepository`)
- Records (e.g., `TMediaAttachment`)
- Functions and Procedures (e.g., `AddImage`, `AttachMediaDlg`)
- Constants (e.g., `THUMB_QUALITY`)

## Writing Documentation

- Use the [FPDoc Editor](https://wiki.lazarus.freepascal.org/FPDoc_Editor) in the Lazarus IDE to write the comments.

## Generating Documentation

To generate documentation:

- Open Lazarus.
- Go to **Tools → FPDoc Editor**.
- Edit or add missing entries.
- Run FPDoc to build the documentation output (HTML, CHM, etc.).

Documentation files are stored in the `docs/` directory of the repository.

## Documentation Structure in Xolmis

- **Source Code Comments** → Within methods documentation, specially in complex ones.
- **XML Files** → Store documentation entries for each unit.
- **Generated Output** → Published in HTML format for developers.

## Best Practices

- Always document **public classes, methods, and types**.
- Use **Short** for concise summaries and **Description** for details.
- Keep parameter names consistent between code and documentation.
- Update FPDoc comments whenever code changes.
- Avoid duplicating information — focus on clarity and accuracy.

## Additional Resources

- [Free Pascal FPDoc Documentation](https://wiki.freepascal.org/FPDoc)
- [Lazarus FPDoc Editor Guide](https://wiki.lazarus.freepascal.org/FPDoc_Editor)
- Xolmis Wiki: [Code Structure and Modules](https://github.com/cbeier-studio/Xolmis/wiki/Code-Structure-and-Modules)
