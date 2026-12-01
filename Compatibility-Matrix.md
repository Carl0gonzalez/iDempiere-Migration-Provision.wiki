# Compatibility matrix

| iDempiere | Upstream base Java | Local PostgreSQL | Platform | Portable verification |
| --- | --- | --- | --- | --- |
| 8.2 | 11 | Source major, upstream minimum unconfirmed | Ubuntu x86_64 | Experimental |
| 9 | 11 | Source major, upstream minimum unconfirmed | Ubuntu x86_64 | Experimental |
| 10 | 11 | 13 in the reported migration | Ubuntu x86_64 | Reported real migration on the original workflow. Development manifest tests are automated. |
| 11 | 17 | Source major, upstream minimum unconfirmed | Ubuntu x86_64 | Experimental |
| 12 | 17 | Source major, upstream minimum unconfirmed | Ubuntu x86_64 | Experimental |
| 13 | 17 | ≥14 in upstream guidance | Ubuntu x86_64 | Compatible at the launcher layout level. Synthetic detection tested. Full migration experimental. |
| 14 development | 17 in the inspected checkout | ≥14 in upstream development guidance | Ubuntu x86_64 | Experimental |

Ubuntu 22.04.5 to Ubuntu 26.04.1 was the reported original environment. The development branch has no end-to-end validation on those servers. Full plugin behavior, attachments and final cutover remain pending. Other Ubuntu releases are unevaluated. Automatic provisioning on other architectures or distributions, remote PostgreSQL and Oracle are outside the current support contract.

Use the Java and PostgreSQL major versions recorded from the source. Check build-specific requirements, Java vendor support, native libraries and PostgreSQL extensions before provisioning. PostgreSQL majors that have reached end of support require explicit operational review. [Upstream prerequisites](https://wiki.idempiere.org/en/Install_Development_Prerequisites) · [Full audit](https://github.com/Carl0gonzalez/iDempiere-Migration-Provision/blob/feature/multi-version-support/docs/compatibility-audit.md)
