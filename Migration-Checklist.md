# Migration checklist

- Inventory application build, plugins, Java, database, fixed ports and external storage.
- Provision an isolated rehearsal destination and verify backup/restore capacity.
- Export the application. Verify both artifact checksums on destination.
- Provision with the original values. Confirm the service is stopped and disabled.
- Restore the matching database. Validate version, key tables, extension support and permissions.
- Synchronize attachments and verify representative operations.
- On destination as sudo-capable operator, start manually using `sudo systemctl start demo-erp.service` and inspect `sudo journalctl -u demo-erp.service -b`. Check HTTPS and OSGi status.
- Validate plugins, UI, reports and integration isolation. Verify schedulers, mail and Hazelcast.
- Freeze source writes, repeat final consistent backups and sync final deltas. Follow the documented production cutover and rollback plan.
