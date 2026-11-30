# Linux File Management Toolkit

A learning project to explore Linux file handling and storage while making personal backups easier to understand and organize.

The motivation comes from multiple mobile backups containing files spread across different folders, including duplicate photos. The long-term goal is to make those files easier to find while keeping the original data safe.

## Lessons

- [Archiving and file verification](archive/archive.md)
- [Compression practice](compression/README.md)

## Project status
ss
Planning stage. There is no implementation yet.

## First milestone

Scan a directory and report exact duplicate files without changing the source files. A possible approach is to compare file sizes first and then calculate content hashes for files with matching sizes.

## Ideas to explore

- Inventory paths, sizes, file types, and timestamps.
- Identify files with the same name but different contents.
- Create and verify backup manifests using hashes.
- Preview an organization plan before copying or moving files.
- Explore visually similar photos that are not exact duplicates.

These are directions for learning, not a fixed feature list. The design and implementation will evolve as the project develops.

## Learning goals

Practice directory traversal, Linux file metadata and permissions, hashing, storage, error handling, testing, and documenting design decisions.

## Safety approach

Start with disposable sample files and read-only scans. Keep separate backups of important data, and review any proposed changes before applying them to personal files.
