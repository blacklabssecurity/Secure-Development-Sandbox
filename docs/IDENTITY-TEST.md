# SDB-006D-R-01 — GitHub identity test

This documentation-only test verifies the authenticated GitHub account used
to publish a development branch and open a pull request to `main`.

- Repository — `blacklabssecurity/Secure-Development-Sandbox`
- Authenticated account — `blacklabssecurity-dev` (GitHub account ID `364151491`), verified through the connector's authenticated profile
- Development branch — `documentation/sdb-006d-r-01-identity-test`
- GitHub base commit — `121330ad9cadd03e75aed4ba8e509298ebc03c9f`

`bash scripts/validate-baseline.sh` ran locally and exited 0 with 77 checks
passed and 0 failed. The local checkout has a different commit ID from the
GitHub base. Both revisions differ from the same initial commit only by the
sandbox authorization document, leaving the validator and its baseline
inputs identical.

The local check covers repository baseline files and configuration.
GitHub records the pull request actor separately. Merge authority, ruleset
enforcement, and hosted checks are outside this local validation.
