# Multi-instance deployments

Inventory distinct original application homes, service names, database names and HTTP, HTTPS and OSGi ports. PostgreSQL roles and a cluster can be shared if credentials and version agree. Different PostgreSQL majors require separate ports and matching clusters. Different Java majors require separate Java paths.

On destination as the regular operator, run `bash provision.sh --dry-run --package first.tar.gz --package second.tar.gz` from the private directory. Substitute the filenames. Check fixed port collisions on destination using `sudo ss -lntp`. Extra source listeners are informational. Verify Hazelcast bind addresses, port range and peer discovery after startup. Isolate source and destination clusters during rehearsals to avoid unintended joining.
