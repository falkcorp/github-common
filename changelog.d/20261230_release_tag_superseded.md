### Fixed

- `reusable-release.yml` no longer fails when a workflow change lands on the
  default branch while a release is waiting or building. GitHub refuses the tag of
  the older commit then, so that run ends with a notice and no release, and the
  newer commit's run makes the release.
