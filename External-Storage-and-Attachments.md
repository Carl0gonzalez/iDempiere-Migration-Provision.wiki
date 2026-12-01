# External storage and attachments

Inventory filesystem and mounted attachment roots separately. The exporter records the conventional sibling `almacenamiento` directory and its direct children. Root paths elsewhere are managed manually. Keep one transfer copy per storage tree and preserve separated tenant paths.

On the source as a migration operator with read access to attachments, use rsync to a destination staging directory writable by that operator. Review metadata and file count before applying on the destination. For example:

```bash
rsync -a --partial --itemize-changes -e ssh /opt/erp/almacenamiento/demo/ operator@destination.example.org:erp-move/attachments/
```

On the destination as an operator with sudo, deploy the staged content to the approved attachment root and verify read/write access as `idempiere`. Avoid world-readable permissions. Validate opening and creating representative attachments in the isolated environment. Freeze source writes before the final DB dump and attachment delta. Record their common cutover point.
