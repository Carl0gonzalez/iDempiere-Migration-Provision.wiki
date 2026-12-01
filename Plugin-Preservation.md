# Plugin preservation

The archive carries installed bundles, fragments, p2, packages and Equinox configuration. Keep an inventory from both servers including bundle versions, and confirm that the destination has the expected native libraries, OS configuration and services used by plugins.

In the local OSGi console of each instance, run `ss` and compare bundle states. Check expected runtime bundles for ACTIVE and expected fragments for RESOLVED. Review unresolved requirements before accepting. In the destination web UI, exercise representative processes, reports, events, integrations and scheduled jobs under controlled conditions.
