# Security

Limit archive, dump, checksum and staging directory access to authorized operators. Keep artifacts on dedicated restricted storage. Transfer using SSH to an independently verified host. SHA-256 checks integrity relative to the sidecar. Verify the source separately.

Use sudo for orchestration. The application and extraction run as `idempiere` and import uses the original PostgreSQL role. Preserve privilege separation. A trusted logical dump may still execute SQL statements under that role. Never upload actual archives, dumps, credentials, properties, keystores or customer logs to issue trackers.

Keep the instance isolated during rehearsal. Review partial resources after any failure. [Security policy](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/blob/feature/multi-version-support/SECURITY.md)
