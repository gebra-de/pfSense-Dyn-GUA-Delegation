# DynGUA-PD 1.0.0_1

This maintenance release fixes recovery when another upstream IA_PD change
arrives while an automatic downstream-prefix replacement is still pending.

## Fixes

- Distinguishes manually staged work from automatic renumbering.
- Drops an unverified intermediate automatic replacement when a newer upstream
  IA_PD becomes authoritative.
- Recalculates the managed pool against the newest upstream while preserving its
  configured pool and delegation lengths where possible.
- Keeps managed firewall aliases empty until the final native Kea pool is verified.
- Collapses an unacknowledged downstream-impact notice directly from the last
  acknowledged origin to the final replacement.
- Marks the assignment **STALE** and removes obsolete native fields if no safe
  replacement exists.
- Requires explicit recovery for legacy pending records whose origin cannot be
  established safely.

## Validation

- Reproduced and verified an A → B → C upstream sequence on pfSense CE 2.9.2.
- Included an upstream delegation-length change from `/60` to `/61`.
- Verified final **ACTIVE** state, native Kea configuration, lease route, and
  per-interface and aggregate DGPD aliases.
- Passed all 74 isolated regression tests, PHP syntax checks, `check-plist`,
  package installation, upgrade preservation, and idempotent reconciliation.
- Installed the test build on the production upstream firewall without
  interrupting native Kea DHCPv4, Kea DHCPv6, or radvd.

## Package

- Software version: `1.0.0`
- FreeBSD package revision: `1`
- Artifact: `pfSense-pkg-dgpd-1.0.0_1.pkg`
- Proposed signed tag: `v1.0.0_1`
- Validated target: pfSense CE 2.9.2 / FreeBSD 16 amd64
- License: Apache-2.0

Back up the pfSense configuration and verify the published SHA-256 checksum
before installing the package.
