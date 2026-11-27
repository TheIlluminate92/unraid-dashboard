# Reset Rackline I/O rate baselines when device identity changes

November 27, 2026. Rackline provider review. Documentation-only handoff to the source owner.

Disk I/O rates bind adjacent samples by device name, major/minor, and uptime. A matching device label and kernel numbers do not necessarily establish continuity after reboot or replacement. The system metrics provider separately reports boot identity.

## Proposed acceptance criteria

Bind rates to boot and reliable device incarnation where available. Suppress uncertain rate comparisons and preserve legitimate zero-valued counters. Qualify boot changes and replacement under reused device identifiers with saved synthetic input. Keep passive reads and avoid opening disks.

## Source and limits

The review covers the published classic provider source pinned below. The current default branch carries the separate WAZ edition. This draft adds an owner handoff to the repository. No provider implementation or package is included. Runtime occurrence and native acceptance remain unverified.

- [Kernel disk counter record](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/io.php#L43-L68)
- [Rate continuity](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/assets/js/model.js#L131-L147)
- [System boot identity](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/metrics.php#L335-L345)
