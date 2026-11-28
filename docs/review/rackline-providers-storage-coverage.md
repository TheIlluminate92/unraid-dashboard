# Keep incomplete Rackline storage inventory distinct from a healthy empty array

November 27, 2026. Rackline provider review. Documentation-only handoff to the source owner.

The storage provider derives array presence from parsed disk rows and timestamps the assembled response when read. Missing or semantically incomplete native input can be indistinguishable from a valid empty layout. Fresh collection time does not establish freshness or coherence of the underlying records.

## Proposed acceptance criteria

Qualify valid pool-only layouts, unavailable native inventory, and asynchronous source updates with existing synthetic fixtures. Represent unknown and partial coverage explicitly while preserving usable independent data. Keep stock read-only collection and sleeping-drive behavior.

## Source and limits

The review covers the published classic provider source pinned below. The current default branch carries the separate WAZ edition. This draft adds an owner handoff to the repository. No provider implementation or package is included. Runtime occurrence and native acceptance remain unverified.

- [Native storage admission and assembly](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/storage.php#L1288-L1358)
- [Array status derivation](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/storage.php#L1033-L1057)
