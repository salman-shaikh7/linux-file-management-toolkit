# Linux File Management Toolkit

A hands-on learning project for Linux file handling and storage. The focus is on understanding how Linux tools handle file contents and metadata, then verifying what happened with disposable sample files.

## Lessons

- [Archiving and file verification](archive/archive.md)
- [Compression practice](compression/README.md)

The TAR and ZIP exercises distinguish file contents, filesystem metadata (such as timestamps and permissions), and embedded metadata. Plain TAR bundles files without compressing them; ZIP combines archiving and compression, while gzip compresses a stream or file. Extraction creates new filesystem objects, so verify contents and metadata separately. The ZIP exercise used SHA-256 to verify file contents; `cmp` can compare bytes directly.

## Project status

Planning stage. There is no implementation yet.

## First milestone

Scan a directory and report exact duplicate files without changing the source files. A possible approach is to compare file sizes first and then calculate content hashes for files with matching sizes.

## Ideas to explore

- Inventory paths, sizes, file types, and timestamps.
- Identify files with the same name but different contents.
- Create and verify backup manifests using hashes.
- Preview an organization plan before copying or moving files.
- Compare filesystem timestamps with metadata embedded in files.

These are directions for learning, not a fixed feature list. The design and implementation will evolve as the project develops.

## Learning goals

Practice directory traversal, Linux file metadata and permissions, hashing, storage, error handling, testing, and documenting design decisions.

## Safety approach

Start with disposable sample files and read-only scans. Keep separate backups of important data, and review any proposed changes before applying them to personal files.
