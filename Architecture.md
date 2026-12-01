# Architecture

Three standalone shell entry points embed Python. Export inventories the application and creates a portable archive. Provision checks the archive, stages an unprivileged extraction and writes a native unit. Restore loads the separate logical backup into the existing empty database while the service remains stopped.

```mermaid
flowchart LR
  A[Source service] --> B[export.sh]
  B --> C[Archive and checksum]
  C --> D[provision.sh]
  A --> E[Separate database and storage copies]
  D --> F[Stopped service and empty database]
  E --> G[restore-db.sh and external file sync]
  F --> G
  G --> H[Acceptance and controlled cutover]
```

The gzip tar starts with `manifest.json`, followed by the original service reference and the `instance/` tree. The manifest identifies the home, Linux account, service, base bundle version, Java major and home, architecture, PostgreSQL cluster port and major, database, role, encoding, locale, extensions and ports. The original unit is reference material. Schema 1 is the 3.0 legacy format. Schema 2 uses the same layout with generalized runtime fields. A schema 2 archive requires the new provisioner.
