# Export guide

On the source server as a sudo-capable operator, run from the private working directory. The default discovery base is `/opt/sas`. Override it with `--base` when appropriate.

```bash
cd ~/erp-move
sudo bash export.sh --base /opt/erp --instance demo-erp --dry-run
sudo bash export.sh --base /opt/erp --instance demo-erp
sha256sum -c -- *.tar.gz.sha256
```

Repeat `--instance` for a named set. Use `--all` to select all or omit selection flags for the interactive menu. Dry-run without selection inspects all discovered instances. `--yes` skips confirmation. `--leave-stopped` leaves affected services stopped. The standard flow attempts to restore a previously running service after the export. Verify state manually after interruptions.

The archive keeps `data/` empty and excludes recognized backup patterns, `dataold`, `.ssh` and paths named `almacenamiento`. Arbitrary backups or logs elsewhere can remain. Review sensitive contents privately. Inspect the original service, runtime and attachments inventory before transfer.
