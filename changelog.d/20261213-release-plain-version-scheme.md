### Added

#### `reusable-release.yml` takes `version-scheme: plain`

A caller can now publish every build under the next plain version (`vX.Y.Z`)
instead of `vX.Y.Z-rc.N`. The prerelease flag is whatever the caller asks for,
and no draft full release is created beside it. This is for repos that promote
a published build to stable (flip its prerelease flag) instead of rebuilding
it. The default, `rc`, is unchanged.
