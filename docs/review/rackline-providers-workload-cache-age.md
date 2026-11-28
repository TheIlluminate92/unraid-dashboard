# Distinguish cached workload notices from current container state

November 27, 2026. Rackline provider review. Documentation-only handoff to the source owner.

The workload provider joins cached update metadata by name and publishes the fresh collection time for the response. A recreated container with the same name can retain notices from an earlier generation. Template verification remains a separate check and does not establish the age of the cached notice.

## Proposed acceptance criteria

Keep current daemon inventory and independently verified template ownership available. Mark cached notices with their own provenance or as unknown when the current run cannot be bound. Qualify a normal update notice, same-name replacement, and missing cache using existing synthetic inputs. Keep notice state separate from action authority.

## Source and limits

The review covers the published classic provider source pinned below. The default branch carries the separate WAZ edition. No implementation or package is included. Runtime occurrence and native acceptance remain unverified.

- [Cached notice lookup](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/workloads.php#L439-L463)
- [Workload row provenance](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/workloads.php#L561-L582)
- [Response collection time](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/workloads.php#L640-L660)
