# Maintainer instructions

## Changelog

A pull request that changes what users of the crate see adds an entry under
"Unreleased" in `CHANGELOG.md`.

## Releasing a new version

[release-plz] makes releases, from the `release-plz` workflow.

1. After each push to `main` with changes that are not yet released,
   release-plz opens or updates a pull request titled `chore: release
   vX.Y.Z`. It sets the version in `Cargo.toml` and puts the unreleased
   changelog entries under a heading for that version.
2. CI does not start on that pull request, because GitHub does not run
   workflows for a pull request that a workflow opened. Close and reopen the
   pull request to start CI.
3. Review and merge the pull request. The workflow then publishes the crate
   to crates.io, pushes the `vX.Y.Z` tag, and creates the GitHub release.

release-plz picks the next version. It proposes a minor version when
[cargo-semver-checks] finds a breaking change and a patch version otherwise.
To release a different version, change `version` in `Cargo.toml` on the
release pull request's branch.

`README.md` names the minor version of the crate. Update it in the release
pull request when the minor version changes.

## crates.io access

The workflow publishes with crates.io [trusted publishing], so the repository
stores no crates.io token. The trusted publisher is set on the crate's
settings page on crates.io, for the `MaterializeInc/rust-frontegg` repository
and the `release-plz.yml` workflow.

[cargo-semver-checks]: https://github.com/obi1kenobi/cargo-semver-checks
[release-plz]: https://release-plz.dev
[trusted publishing]: https://crates.io/docs/trusted-publishing
