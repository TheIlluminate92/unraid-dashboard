# Keep Rackline Docker statistics aligned with the inspected run generation

November 27, 2026. Rackline provider review. Documentation-only handoff to the source owner.

The provider inspects running state and generation before collecting statistics. The existing guide notes that these calls are not atomic. A same-ID restart between them can make generation evidence uncertain. Existing validation checks the sample time against the earlier observed start.

## Proposed acceptance criteria

Qualify a change of run generation while staged reads are in progress. Emit only a verified sample or explicit unavailable value. Prevent rate deltas across a restart. Preserve existing time, batch, and per-request bounds.

## Source and limits

The review covers the published classic provider source pinned below. The current default branch carries the separate WAZ edition. This draft adds an owner handoff to the repository. No provider implementation or package is included. Runtime occurrence and native acceptance remain unverified.

- [Inspection and statistics association](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/containers.php#L143-L190)
- [Documented non-atomic boundary](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/docs/RACKLINE.md#L293-L295)
