# Transfer guide

From the source as the regular migration operator, send the exact archive and SHA-256 together. The destination directory must already exist and be private. Use either SCP or resumable rsync. Substitute the actual filenames.

```bash
cd ~/erp-move
scp demo-erp-20260101-120000.tar.gz{,.sha256} operator@destination.example.org:erp-move/
rsync -av --partial --progress -e ssh demo-erp-20260101-120000.tar.gz{,.sha256} operator@destination.example.org:erp-move/
```

An intermediary workstation can pull from source to a mode 0700 directory and then send the same pair to the destination. Keep separate dump and attachment transfers restricted at both hops. After the transfer, log in to destination as the operator, change to `~/erp-move` and run `sha256sum -c demo-erp-20260101-120000.tar.gz.sha256`. Verify the database dump checksum separately.
