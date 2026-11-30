# Compression practice

This folder holds the separate ZIP and gzip experiment. `data/` contains copies of the archival lesson’s practice files. `data-original-metadata.txt` records the folder and files before compression; `original-file-metadata.txt` is the earlier snapshot of the sample before it was moved into `data/`. The practice files and generated results stay local.

Run future experiment commands from this directory unless stated otherwise.

## ZIP experiment

From this directory, we created and inspected an archive:

```bash
zip -r data.zip data
unzip -v data.zip
unzip -n data.zip -d zip-extracted
stat -- zip-extracted/data zip-extracted/data/* > zip-extracted-metadata.txt
```

`zip -r` packages the directory and normally compresses entries when useful. `unzip -v` lists original and compressed sizes, method, modification time and CRC-32; `unzip -n` extracts without overwriting existing files. `stat` records filesystem metadata for comparison with `data-original-metadata.txt`.

The four original files totalled 12,886 bytes. ZIP stored 4,096 bytes of file data and the complete archive occupied 4,926 bytes. The 24-byte text file was stored without compression; the PDF, PNG and other text file used Deflate. Results depend on the content and settings.

We calculated SHA-256 hashes for original and extracted files:

```bash
for file in data/*; do
    name=${file#data/}
    printf '%s\n' "$name"
    sha256sum -- "$file" "zip-extracted/data/$name"
    printf '\n'
done | tee zip-hash-comparison.txt
```

All four pairs matched, strongly indicating their contents survived the round trip. The loop prints pairs for manual comparison; it does not report extra files or automatically compare hashes. A pre-archive checksum manifest would provide a stronger baseline for a future experiment.

Sizes and permissions matched in our snapshots. Modification times matched to the second, but fractional seconds were lost; inodes, birth times and change times differed after extraction. Owner and group appeared as `sal/sal` in both snapshots. Results depend on the ZIP tools, options and filesystem. Filesystem metadata is separate from embedded metadata inside a file: changing embedded metadata changes file bytes and thus normally changes its hash.

## Next

Try gzip with a TAR archive, then compare the restored contents and metadata. Keep original files and independent backups while experimenting.
