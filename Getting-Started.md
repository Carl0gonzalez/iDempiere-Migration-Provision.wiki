# Getting started

Plan an isolated rehearsal. Obtain sudo access, SSH access, space for the application, logical database restore and attachments, and a destination Ubuntu x86_64 host running systemd. Use Bash, Python 3.9+, GNU tar, PostgreSQL client/cluster tools and iproute2. An interactive terminal is needed for menus and credential prompts. Check repository availability for the source's exact PostgreSQL major.

On the workstation as your regular user, download the scripts:

```bash
git clone --branch feature/multi-version-support https://github.com/Carl0gonzalez/iDempiere-Migration-Provision.git
cd iDempiere-Migration-Provision
for host in source.example.org destination.example.org; do
  ssh "operator@$host" 'install -d -m 700 "$HOME/erp-move"'
  scp export.sh provision.sh restore-db.sh "operator@$host:erp-move/"
done
```

1. On the source, inventory `demo-erp` under `/opt/erp`, capture a separate database dump and export the stopped application. See [Source Server Preparation](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Source-Server-Preparation) and [Export Guide](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Export-Guide).
2. Transfer archive, SHA-256, database dump and storage separately using [Transfer Guide](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Transfer-Guide).
3. On destination, inspect and provision from the private directory using [Destination Provisioning](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Destination-Provisioning).
4. As a destination operator, place the trusted database dump into the instance's data directory, inspect and restore. Use [Database Restoration](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Database-Restoration).
5. Synchronize and check attachments, isolate integrations and run the controlled acceptance steps in [Migration Checklist](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/wiki/Migration-Checklist).
