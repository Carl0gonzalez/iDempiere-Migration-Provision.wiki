# Troubleshooting

| Symptom | Check and action |
| --- | --- |
| Root-created parent blocks traversal after a restrictive umask | On destination as operator run `sudo namei -l /opt/erp/demo-erp`. Review each parent for execute access under idempiere. Correct only the affected shared parent with the administrator. |
| Menu fails or whiptail complains | Use a real TTY from the operator's terminal, or select explicit names. `--yes` skips confirmation and credential prompts may still apply. |
| PostgreSQL authentication fails or a role already exists | From destination as operator test `psql -X -h localhost -p 5432 -U adempiere -d demo_erp` and enter the password interactively. Confirm cluster and HBA rules. Preserve shared role credentials. |
| Hazelcast reports a busy port | On destination as operator use `sudo ss -lntp`, then review configured ranges and cluster peers from the application's logs. |
| Unit cannot be enabled | On destination as operator inspect `sudo systemctl cat demo-erp.service`. A generated unit includes `[Install]`. Check whether the service points to a different unit or a SysV wrapper. |
| Direct HTTP repeats the login | Validate the expected HTTPS origin, session cookies, redirects and forwarded scheme. |
| Mail configuration errors | Inspect the destination journal and application mail configuration in isolation. Verify relay reachability and prevent traffic to real recipients during rehearsal. |
| Logical restore has a different physical size | Compare logical row counts, schema, indexes and accepted processes. Storage size can differ due to bloat, statistics and index rebuilds. |
| SFTP cannot enter a protected directory | As operator stage an authorized copy in your private SSH-accessible folder. Preserve restricted permissions on the original. |
