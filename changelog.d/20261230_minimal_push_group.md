### Fixed

- `reusable-ci-minimal.yml` groups pushes by commit. Several pushes to one branch
  in a row no longer cancel each other's jobs and leave the calling run cancelled.
