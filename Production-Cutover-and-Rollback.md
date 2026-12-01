# Production cutover and rollback

Decide the maintenance window, DNS TTL, owners, backups, acceptance criteria and rollback cutoff before touching production. Stop writes from users, integrations, jobs and mail on the source. Prevent destination jobs from generating side effects while the source is active.

Capture a final consistent database dump and attachment delta. Restore into the approved empty final destination database. Confirm schema, key record counts, service health, HTTPS, plugin behavior, external attachments and monitored integrations. Move routing only after the operator accepts the restored state. Enable automatic start after acceptance.

For rollback, stop destination writers first and restore traffic to the approved rollback endpoint. Reconcile any transactions written after switching. Changing DNS alone does not replay those transactions. Retain both systems' logs and backups under the approved retention policy.
