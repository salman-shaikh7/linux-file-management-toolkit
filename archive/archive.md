# Lesson 1: Archiving and file verification

## Goal

Explore what happens to file contents and filesystem metadata when a directory is archived with TAR and extracted. TAR combines files into an archive; a plain `.tar` archive does not compress them.

## Archiving and compression

**Archiving** packages files and directories into a container, usually recording their paths and some metadata. **Compression** encodes data to reduce its size. They solve different problems and can be used together:

```text
files and folders → data.tar → data.tar.gz
                     archive    compress
```

Compression savings depend on the content: text often compresses well, while JPEG images and MP4 videos are already compressed and may save little. A compressed archive can even be larger than its input because of overhead. Creating an archive alone is not a backup strategy: a backup also needs independent copies and a tested way to restore them.

### Common tools and formats

| Tool or format | Purpose | Common use |
|---|---|---|
| `tar` / `.tar` | Archives files and directories without compression by default | Packaging Linux files and preserving selected metadata |
| `cpio` / `.cpio` | Archives a supplied list of files | Linux system archives and initramfs images |
| `ar` / `.a` | Archives files, especially compiled object files | Static libraries and some package formats |
| `gzip`, `bzip2`, `xz`, `zstd` | Compress a data stream or file; commonly paired with TAR | Compressed archives such as `.tar.gz`, `.tar.xz`, and `.tar.zst` |
| `zip` / `.zip` | Archives multiple files and can compress each entry; store mode skips compression | Sharing across Linux, Windows, and macOS |
| `7z` / `.7z` | Archives and supports compression | Compressed collections handled by compatible 7-Zip tools |

Format support, compression speed, and metadata preservation vary by tool, options, filesystem and platform. In particular, don't assume that permissions, ownership, timestamps, ACLs or extended attributes will all survive a transfer: choose the appropriate options and test a restore.

### Why archive files?

- **Transfer or distribute:** bundle a directory tree into one file for sending or releasing software.
- **Back up and restore:** package a set of files for storage and later extraction, with separately maintained backup copies.
- **Keep a snapshot for a task:** capture files as they were at a point in time, such as logs for troubleshooting. Files changing during creation may not form a consistent snapshot.
- **Package system components:** create package contents, static libraries or early-boot filesystem images.

Archives preserve data and metadata according to the format and settings used; they do not automatically deduplicate files or protect against corruption. Checksums and restore tests help verify results.

## Practice workflow

From the project directory, first run `cd archive`. Run the commands below from the `archive` directory. The sample `data` directory contains text, image, and PDF files. Use a separate extraction directory to avoid overwriting the originals. The existing experiment already has `data.tar` and `extracted`; use a fresh practice directory if repeating the creation and extraction steps.

```bash
# Inspect files and record the original filesystem metadata.
ls -lh data
du -sh data
stat -- data data/* > original-file-metadata.txt

# Create an uncompressed TAR archive and inspect it.
tar -cvf data.tar data
tar -tvf data.tar
stat -- data.tar > tar-file-metadata.txt

# Extract into a separate directory and record its metadata.
mkdir extracted
tar -xvf data.tar -C extracted
stat -- extracted/data extracted/data/* > extracted-file-metadata.txt
```

`du -sh` reports disk usage; `stat` reports filesystem metadata. In `tar`, `-c` creates, `-t` lists, `-x` extracts, `-v` shows details, `-f` specifies the archive, and `-C` selects the extraction directory. `data/*` covers non-hidden immediate entries; `find data -exec stat -- {} +` also traverses subdirectories and includes hidden entries.

Compare contents using SHA-256. Generate the manifest from the originals before archiving in future experiments, so it captures a baseline before the operation being tested:

```bash
cd data
sha256sum * > ../checksums.txt
cd ../extracted/data
sha256sum -c ../../checksums.txt
cd ../..
```

`sha256sum -c` checks listed files relative to the current directory. This example covers non-hidden immediate files and does not detect extra files. A matching hash is strong evidence of matching content; it does not compare filesystem metadata. Keep the manifest somewhere trusted for later verification.

For a direct byte-by-byte comparison of two available files:

```bash
cmp data/sample.txt extracted/data/sample.txt
echo $?
```

`cmp` exits with 0 for identical content, 1 for differences, and 2 for an error. Run `echo $?` immediately after `cmp`. Hashes are especially useful for verification later or across servers; `cmp` compares bytes directly.

## Results from this experiment

- All four extracted files matched the saved SHA-256 checksums. The manifest was created after extraction, so it compared the then-current originals with the extracted files, not a pre-archive hash baseline.
- Sizes and permissions matched in the recorded `stat` snapshots. Owner and group were `sal/sal` in both; this alone does not establish how ownership would be restored under another user.
- Modification times matched to the second, but fractional seconds were lost in this particular TAR creation and extraction. Other TAR formats and options may preserve different metadata.
- Inodes, birth times, change times, and recorded access times differed. Extracted files are new filesystem objects; access time may change when a file is read.
- The TAR file was 20,480 bytes, while the four original file contents totalled 12,886 bytes. Archive headers and padding add overhead.
- `stat` describes filesystem metadata; embedded metadata, such as PDF properties, is part of the file contents. `pdfinfo data/practice-document.pdf` can inspect PDF information if `pdfinfo` is installed.

## Next experiment

Compress the TAR archive, compare its size, and verify the restored content. Keep the original files and the uncompressed archive for comparison.

## Broader topics to revisit

The following topics were explored at a high level and provide a roadmap for future lessons.

Concepts learned in this chat
1. Linux filesystem fundamentals
- File types vs. file formats
- Seven Linux file types
  - Regular files
  - Directories
  - Symbolic links
  - Character devices
  - Block devices
  - Named pipes (FIFO)
  - Sockets
- Inodes
- Directory entries
- Data blocks
- File ownership (UID and GID)
- File permissions
- Hard links and symbolic links
- File timestamps (atime, mtime, ctime, btime)
- Extended attributes
2. File metadata and privacy
- Filesystem metadata vs. embedded metadata
- Metadata preservation during file transfers
- PDF metadata
- Image metadata (EXIF)
- GPS metadata and geotagging
- Screenshot metadata
- Metadata privacy and security risks
- Metadata extraction and removal
- Digital forensics
- OSINT (Open-Source Intelligence)
- OPSEC (Operational Security)
Tools: stat, file, exiftool, pdfinfo, mat2, strings
3. Archiving and compression
- Archiving vs. compression
- Extraction vs. decompression
- Compression ratio
- Compression speed
- Cross-platform compatibility
- Linux metadata preservation
Category	Tools and formats
Archiving	TAR, CPIO, AR
Compression	Zstandard, Gzip, LZ4, XZ, Bzip2, Brotli, Pigz
Archiving + compression	ZIP, 7-Zip, RAR, TAR.GZ, TAR.ZST, TAR.XZ

4. File management and transfer
- Local file copying and moving
- Remote file transfer
- Incremental file synchronization
- Metadata-preserving transfers
- Internet file downloads and uploads
- Cloud storage transfers
- Network filesystem mounting
- Disk cloning and imaging
Category	Tools
Local operations	cp, mv, dd, install, ln
Remote transfers	scp, sftp, rsync, ftp, lftp
Internet transfers	curl, wget, aria2
Cloud transfers	rclone, azcopy, AWS CLI, GCloud CLI, s5cmd
Network filesystems	NFS, SMB, SSHFS, BlobFuse2

5. Backup and recovery
- Copying vs. synchronization vs. backup
- Incremental backups
- Snapshot-based backups
- Deduplication
- Backup encryption
- Backup retention
- Disk recovery
- Kubernetes backups
Tools: Restic, BorgBackup, Kopia, Duplicity, Timeshift, Clonezilla, Velero
6. Cryptography fundamentals
- Symmetric encryption
- Asymmetric encryption
- Public and private keys
- Cryptographic key pairs
- RSA
- AES
- Ed25519
- X25519
- ECDSA
- ECDH
- PGP/OpenPGP encryption
- Primary keys and subkeys
- Key separation
- Key rotation
7. Hashing and checksums
- Cryptographic hashing
- File checksums
- Fixed-length hashes
- Hash collisions
- Collision resistance
- File corruption detection
- Limitations of checksums
- File content vs. metadata hashing
Algorithms: CRC32, MD5, SHA-1, SHA-256, SHA-512, BLAKE3
8. Digital signatures
- Digital signature generation
- Signing using a private key
- Verification using a public key
- Relationship between hashing and signing
- Detached signatures
- Embedded signatures
- Signature file structure
- RSA signature mathematics
- Tampering detection
- Sender authenticity
- Data integrity
- Non-repudiation
- Public key fingerprint verification
9. Secure file transfer
- SSH authentication
- SSH public and private keys
- SSH server host keys
- SFTP transport security
- PGP file-level encryption
- PGP digital signatures
- Public key exchange
- Checksum verification
- Temporary filenames for incomplete uploads
- File validation
- Delivery acknowledgment (ACK)
- Secure automated vendor integrations
10. Digital certificates and PKI
- Digital certificates
- X.509 certificate standard
- Certificate Authority (CA)
- Root CA
- Intermediate CA
- Certificate chain of trust
- Certificate Signing Request (CSR)
- Certificate issuance
- Self-signed certificates
- Certificate trust stores
- Certificate expiration
- Certificate renewal
- Certificate revocation
- Certificate verification
- Public Key Infrastructure (PKI)
- TLS/SSL certificates
- HTTPS
- TLS handshake
- Client certificates
- Mutual TLS (mTLS)
- Code signing certificates
- Certificate file formats (.pem, .crt, .cer, .key, .csr, .pfx, .p12, .der)
