### Added

- `reusable-ci.yml` takes a `go-cache` input. Set it to `false` to stop Go CI
  from saving setup-go's own Go cache in a repository that manages its caches
  itself. The default, `true`, changes nothing.
