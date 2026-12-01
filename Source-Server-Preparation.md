# Source server preparation

As a sudo-capable operator on the source, inventory the service, process, effective Java path, ports, storage mounts and database role. Review the bundle list and original unit privately. Ensure the destination can reproduce the absolute installation and Java paths, PostgreSQL major, locale, extensions and ports.

```bash
sudo systemctl cat demo-erp.service
sudo ss -lntp
df -h /opt "$HOME"
sudo -u postgres psql -X -p 5432 -d demo_erp -c 'SHOW server_version;'
sudo -u postgres psql -X -p 5432 -d demo_erp -c 'SELECT extname FROM pg_extension;'
```

On a rehearsal with PostgreSQL 13 at port 5432, run on the source as the operator with sudo and from the private working area. Replace the executable major and port from inventory. Obtain the backup at a point consistent with external storage.

```bash
cd ~/erp-move
umask 077
sudo -u postgres /usr/lib/postgresql/13/bin/pg_dump -p 5432 -Fc demo_erp > demo-erp.dmp
sha256sum demo-erp.dmp > demo-erp.dmp.sha256
```

Review ownership and extension requirements before restoring under the application role. For final cutover, stop writers and integrations before taking the final database snapshot and attachment delta.
