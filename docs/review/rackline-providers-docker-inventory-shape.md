# Distinguish an empty Docker inventory from an invalid response in Rackline

November 27, 2026. Rackline provider review. Documentation-only handoff to the source owner.

The provider's transport decodes JSON into PHP arrays before checking that inventory is a list. That conversion can collapse distinct wire shapes into the same value. An invalid inventory can be reported as an available Docker service with zero workloads.

## Proposed acceptance criteria

Preserve and validate the inventory response type through the transport boundary. Qualify a legitimate empty inventory, an invalid response shape, and a valid populated inventory with existing synthetic endpoint fixtures. Report unavailable or partial status when evidence is incomplete and preserve valid empty behavior.

## Source and limits

The review covers the published classic provider source pinned below. The current default branch carries the separate WAZ edition. This draft adds an owner handoff to the repository. No provider implementation or package is included. Runtime occurrence and native acceptance remain unverified.

- [Inventory validator](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/containers.php#L18-L38)
- [Transport decode](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/containers.php#L103-L108)
- [Workloads availability](https://github.com/TheIlluminate92/unraid-dashboard/blob/248ba158b09ab2103691e4033ec8146c73cb0cb6/src/rackline-dashboard-plugin/source/usr/local/emhttp/plugins/rackline.dashboard/include/workloads.php#L608-L660)
