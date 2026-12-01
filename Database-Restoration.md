# Database restoration

Use plain PostgreSQL SQL or a PostgreSQL custom dump (`PGDMP`). The file must be named `ExpDat.dmp` inside the instance `data/` directory. For other containers, prepare a separately verified supported dump. Do not use a dump from another instance. Confirm its hash, ownership, required roles and extensions.

On destination as the operator with sudo, with the application and DB clients disconnected:

```bash
cd ~/erp-move
sha256sum -c demo-erp.dmp.sha256
sudo install -o idempiere -g "$(id -gn idempiere)" -m 600 demo-erp.dmp /opt/erp/demo-erp/data/ExpDat.dmp
sudo bash restore-db.sh --base /opt/erp --instance demo-erp --dry-run
sudo bash restore-db.sh --base /opt/erp --instance demo-erp
```

Check `AD_User` and `AD_System` output and confirm the service remains stopped. Restore uses one transaction per database. For a failed post-check, inspect whether the import already committed before considering a retry. Reconnect applications only after acceptance. On destination as the administrator, run `sudo -u postgres vacuumdb -p 5432 --analyze-in-stages demo_erp` after validation if appropriate for workload and maintenance policy. Adjust the port to match inventory.
