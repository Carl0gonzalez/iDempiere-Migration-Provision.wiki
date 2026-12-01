# Destination provisioning

From the private working directory on destination as a sudo-capable operator, install the basic toolchain and inspect the chosen archive. Replace the archive name with the one transferred.

```bash
sudo apt-get update
sudo apt-get install python3 iproute2 tar locales postgresql-client-common postgresql-common
cd ~/erp-move
bash provision.sh --package demo-erp-20260101-120000.tar.gz --dry-run
sudo bash provision.sh --package demo-erp-20260101-120000.tar.gz
```

Repeat `--package` for several archives. Select explicit packages when multiple copies of one instance exist. `--inspect` aliases dry-run. Dry-run checks package structure and selected resources. It does not perform destination host preflight. `--skip-deps` assumes the tools and runtimes already exist. Use `--pgdg` only when you authorize the script to configure the PGDG APT repository. Install unavailable legacy versions through an approved source. For nonstandard Java paths, prepare the matching JDK manually before execution.

Original path, unit name and fixed ports must be available. Existing PostgreSQL roles are reused after authentication and an existing database must have the expected owner. Verify locale and extension availability for existing databases yourself. Use `--no-create-db` if the DBA prepares the empty database separately. Review `--storage-dir` for older manifests and `--no-storage-dirs` when you manage storage yourself. The script creates the service stopped and disabled.
