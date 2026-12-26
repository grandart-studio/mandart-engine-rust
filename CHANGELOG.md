# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.5.0] - 2026-12-26

### Added

- CLI integration tests covering preview generation, exit codes,
  source preservation, supported interior color representations,
  overwrite protection, resource limits, and batch processing.
- Direct regression test for exclusive preview file creation.
- Security policy and private vulnerability reporting guidance.
- Dependabot monitoring for Cargo workspace dependencies.
- SBOM generation and comparison workflows and scripts.

### Changed

- Transferred repository ownership to GrandArt Studio and updated
  repository links and metadata.
- Rewrote Git history to remove generated artifacts, reducing the
  repository clone size from 2.37 GiB to 16.37 MiB (99.3% reduction).
- Normalized historical commit and release tag email metadata to use
  the maintainer's GitHub noreply address.

### Removed

- Generated output files and operating system metadata from Git tracking.
- Duplicate Markdown lint configuration.
- Obsolete Swift reference calculations and associated configuration
  and documentation.

---

## [0.4.0] - 2026-11-30

### Added

- Native CLI preview generation from individual MandArt picture
  definitions.
- Aspect-ratio-preserving PNG previews with configurable dimensions
  and Lanczos3 downsampling.
- Preview generation resource safeguards and overwrite protection.
- Regression tests for preview dimensions and image preservation.
- Native CLI `--version` reporting for provenance records.

### Fixed

- Support both object-based and array-based MandArt interior color
  representations when loading picture definitions.
  In 129, the mandColor key is absent.
  In 3, the mandColor key is an object, with keys id, num, r, g, b and color, with color holding red, green, blue.
  In 4, the mandColor key is an array of three integers, all [0, 0, 0].
- Accepted zero color spacing and negative iteration offsets during preview
  validation so contributed definitions are not rejected.

---

## [0.3.0] - 2026-11-30

### Fixed

- Corrected mathematical coordinate and rotation conventions to match
  the original Swift MandArt implementation.

### Changed

- Synchronized workspace package versions.
- Clarified the historical rotation convention in ROTATION.md.

---

## [0.2.0] - 2026-11-28

### Added

- Native regression tests for empty and inconsistent color palettes.
- Geometry cache verification covering all ten mathematical shape parameters.
- Test-only instrumentation to count actual geometry computations.
- 28 WebAssembly tests verifying geometry computation, cache reuse,
  cache invalidation, and recoloring behavior.
- Verification that invalid palettes do not initiate mathematical computation.
- 17 deterministic fixtures for cross-target numerical agreement.
- Native reference image generator using the existing core computational pipeline.
- Reference image validation for dimensions, RGBA component counts,
  row-major representation, and opacity.
- Reproducible native RGBA reference results for subsequent WASM comparison.
- Apache License 2.0 for software source code and distributions.
- Copyright and attribution notices preserving the original MandArt heritage.
- Machine-readable software citation metadata using CITATION.cff.
- Package-specific README files for mandart-core, mandart-cli, and mandart-wasm.
- Cargo package metadata supporting independent crate distribution.
- Explicit Cargo package inclusion rules.
- Registry-compatible internal dependency version declarations.
- Reusable pre-release workflow with native reference artifact generation.
- Dedicated crates.io and Rust-to-WASM npm publication workflows.
- OIDC Trusted Publishing configuration in publication workflows.
- npm distribution packaging with explicit content and version verification.
- SHA-256 verification of npm publication artifacts.
- Reusable npm distribution packaging and verification script
  for local development and automated publication.

### Changed

- Simplified palette index wrapping using modulo arithmetic.
- Renamed the native CLI executable from main to mandart-cli.
- Distinguished software licensing from copyright retained
  for original MandArt artwork and artistic picture definitions.
- Expanded repository documentation for Rust, native CLI,
  JavaScript, and WebAssembly consumers.
- Separated GitHub Release publication from registry publication.
- Restricted elevated workflow permissions to registry publication jobs.

### Fixed

- Prevented an infinite loop when coloring with an empty palette.
- Preserved interior colors and image dimensions when native coloring
  encounters an invalid palette.
- Rejected empty and inconsistent palettes at the WASM image generation boundary.
- Corrected nested shell script invocation for cross-platform compatibility.
- Excluded unintended generated images from published Cargo packages.
- Replaced substring-based GitHub Pages hostname detection
  with exact hostname matching.

---

## [0.1.0] - 2026-11-28

### Added

- Initial Rust computational engine for MandArt fractal art.
- Cargo workspace with shared core, native CLI, and WebAssembly crates.
- Rust 2024 edition and locked workspace dependencies.
- Mandelbrot and generalized fractal calculations with configurable powers.
- Fractional iteration calculations with configurable magnification,
  center coordinates, rotation, and escape radius.
- Configurable color palettes, color spacing, and interior colors.
- Shared picture definition parsing for existing `.mandart` files.
- Row-major grid representation and reconstruction.
- CSV serialization and deserialization of iteration and color grids.
- PNG image generation and WebAssembly-compatible RGBA output.
- Precision-preserving iteration grid caching for responsive recoloring.
- Documented computational architecture and mathematical rotation conventions.
- Native integration and documentation tests.
- WebAssembly API and grid cache integration tests.
- Repeatable development, dependency auditing, verification, and release scripts.
- Strict formatting and Clippy verification.
- GitHub Actions workflows for pre-release verification, link checking,
  SBOM generation, and release publication.

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible additions
  - **PATCH** - fixes, documentation, tooling
- Before 1.0.0, public APIs may change between minor releases.
- Package versions are declared in Cargo manifests.
- Git tags identify the corresponding source releases.
- Tag `vX.Y.Z` to initiate registry publication.
- GitHub Releases are created for major and minor releases (`vX.Y.0`).
- Published registry versions MUST NOT be overwritten or reused.

## Distribution

The MandArt Rust workspace provides three package distributions.

| Package                    | Registry  | Publication Workflow     |
| -------------------------- | --------- | ------------------------ |
| `mandart-core`             | crates.io | `release-rust-cargo.yml` |
| `mandart-cli`              | crates.io | `release-rust-cargo.yml` |
| `@denisecase/mandart-wasm` | npm       | `release-rust-npm.yml`   |

The workspace root package and the Rust WebAssembly wrapper
are not independently published to crates.io.

The standard `release-on-tag.yml` workflow handles GitHub Releases.

## Initial Registry Publication (One-Time Setup)

Complete these tasks when establishing new registry packages.
For existing packages transferred to a new GitHub organization,
review Tasks A, G, and H only.

### Task A. Configure GitHub environments

Open repository [Settings / Environments](https://github.com/grandart-studio/mandart-engine-rust/settings/environments).

Create or verify two environments:

- `crates-io`
- `npm`

No publication secrets are required for Trusted Publishing.

### Task B. Configure crates.io authentication

Create an account at <https://crates.io/>.

Run in **Git Bash**:

```bash
cargo search mandart-core --limit 10
cargo search mandart-cli --limit 10
```

Create an initial publication API token at
<https://crates.io/settings/tokens>.

| Setting            | Value                    |
| ------------------ | ------------------------ |
| Name               | mandart-initial-publish  |
| Scope              | publish-new              |
| Crate restrictions | None                     |

Never commit or share the API token.

```bash
cargo login
```

### Task C. Configure npm authentication

Create an account at <https://www.npmjs.com/>.
Enable two-factor authentication and securely save recovery codes.

```bash
npm login --auth-type=web
npm whoami
npm view @denisecase/mandart-wasm
```

An HTTP 404 is expected if the package does not yet exist.

### Task D. Publish the initial core library (FIRST TIME)

Complete Tasks 1–3 of the Release Procedure first.
Commit the prepared source before publishing.

```bash
cargo package --locked --list -p mandart-core
cargo publish --locked -p mandart-core --dry-run
```

After successful verification:

```bash
cargo publish --locked -p mandart-core
cargo info mandart-core
```

### Task E. Publish the initial native CLI (FIRST TIME)

The required core dependency must already be published.

```bash
cargo package --locked --list -p mandart-cli
cargo publish --locked -p mandart-cli --dry-run
```

After successful verification:

```bash
cargo publish --locked -p mandart-cli
cargo info mandart-cli
```

### Task F. Publish the initial WebAssembly package (FIRST TIME)

Use the package generated by Task 2 of the Release Procedure.

```bash
VERSION=$(node -p "require('./public/pkg/package.json').version")

npm publish "./dist-npm/denisecase-mandart-wasm-$VERSION.tgz" \
    --access public --ignore-scripts --dry-run
```

After successful verification:

```bash
npm publish "./dist-npm/denisecase-mandart-wasm-$VERSION.tgz" \
    --access public --ignore-scripts

npm view "@denisecase/mandart-wasm@$VERSION" --prefer-online
```

Complete interactive authentication when requested.

### Task G. Configure crates.io Trusted Publishing

Configure a Trusted Publisher for each crate:

- <https://crates.io/crates/mandart-core/settings>
- <https://crates.io/crates/mandart-cli/settings>

| Setting           | Value                  |
| ----------------- | ---------------------- |
| Repository owner  | grandart-studio        |
| Repository name   | mandart-engine-rust    |
| Workflow filename | release-rust-cargo.yml |
| Environment name  | crates-io              |

After configuring both crates, revoke the initial API token
at <https://crates.io/settings/tokens>.

```bash
cargo logout
```

### Task H. Configure npm Trusted Publishing

Open <https://www.npmjs.com/package/@denisecase/mandart-wasm/access>.

Configure a GitHub Actions Trusted Publisher.

| Setting              | Value                |
| -------------------- | -------------------- |
| Organization or user | grandart-studio      |
| Repository           | mandart-engine-rust  |
| Workflow filename    | release-rust-npm.yml |
| Environment name     | npm                  |
| Allowed operation    | npm publish          |

### Task I. Create the initial GitHub Release (FIRST TIME)

Only use this procedure if the corresponding registry versions
were already published manually.

Temporarily disable:

- release-rust-cargo.yml
- release-rust-npm.yml

Keep release-on-tag.yml enabled.

Run in **Git Bash**:

```bash
VERSION=$(node -p "require('./public/pkg/package.json').version")

git status --short --branch
```

Confirm the prepared source is committed and pushed.

```bash
git tag "v$VERSION" -m "$VERSION" &&
git push origin "v$VERSION"
```

Verify the GitHub Release.
Re-enable both registry publication workflows.

All subsequent releases use the following Release Procedure.

## Release Procedure

Follow these numbered tasks for every subsequent release.

### Task 0. Configure and Update Development Tools (As Needed)

Run in **PowerShell**:

```pwsh
nvm list
nvm list available
node --version
npm --version
```

Run in **Git Bash**:

```bash
rustup show active-toolchain
rustc --version
cargo --version
wasm-pack --version
```

Update and inspect GitHub Actions workflows as needed:

```bash
uvx gha-tools autoupdate --pin=all --write .github/workflows
uvx zizmor@latest .github/ --fix=all
```

### Task 1. Update Release Metadata

Update the version and release date in the following files:

1. [Cargo.toml](./Cargo.toml) - package version AND mandart-core dependency version.
2. [mandart-core/Cargo.toml](./mandart-core/Cargo.toml) - package version.
3. [mandart-cli/Cargo.toml](./mandart-cli/Cargo.toml) - package version AND mandart-core dependency version.
4. [mandart-wasm/Cargo.toml](./mandart-wasm/Cargo.toml) - package version AND mandart-core dependency version.
5. [mandart-wasm/package.json](./mandart-wasm/package.json) - package version.
6. [CITATION.cff](./CITATION.cff) - version and date-released.
7. [mandart-core/CITATION.cff](./mandart-core/CITATION.cff) - synchronized below.
8. [mandart-cli/CITATION.cff](./mandart-cli/CITATION.cff) - synchronized below.
9. [README.md](./README.md) - review version-specific references.
10. [mandart-core/README.md](./mandart-core/README.md) - review version-specific references.
11. [mandart-cli/README.md](./mandart-cli/README.md) - review version-specific references.
12. [mandart-wasm/README.md](./mandart-wasm/README.md) - review version-specific references.
13. [CHANGELOG.md](./CHANGELOG.md) - release version, release date, and comparison links.

All four workspace package versions and internal mandart-core
dependency versions MUST agree.

Run in **Git Bash**:

```bash
grep -nE '^(version =|mandart-core =)' Cargo.toml mandart-{core,cli,wasm}/Cargo.toml

cargo check --workspace
```

Synchronize licensing, attribution, and citation files:

```bash
for crate in mandart-core mandart-cli; do
    cp LICENSE "$crate/"
    cp NOTICE "$crate/"
    cp CITATION.cff "$crate/"
done

uvx cffconvert --validate
npx markdownlint-cli2 --fix
```

The generated [public/pkg/package.json](./public/pkg/package.json)
is updated by the WebAssembly build.
Do not edit it manually.

### Task 2. Prepare and Verify All Packages (do not publish)

Run in **Git Bash**, with

```bash
bash ./sit-mandart.sh
```

Stop if any check fails.

### Task 3. Inspect Package Metadata

```bash
cat public/pkg/package.json
ls -lh dist-npm/
```

Verify the package versions, licenses, and attribution requirements.

### Task 4. Commit, Push, and Verify

```bash
VERSION=$(node -p "require('./public/pkg/package.json').version")

git add -A
git commit -m "Prepare $VERSION" &&
git push -u origin main
```

Verify successful checks on
[GitHub Actions](https://github.com/grandart-studio/mandart-engine-rust/actions).

### Task 5. Tag and Publish

Verify Trusted Publishing is configured for all three packages,
both publication workflows are enabled, and the intended version
has not already been published.

```bash
VERSION=$(node -p "require('./public/pkg/package.json').version")

git status --short --branch
```

Confirm the working tree is clean and synchronized with origin/main.

```bash
git tag "v$VERSION" -m "$VERSION" &&
git push origin "v$VERSION"
```

Publication is handled automatically by GitHub Actions.
Do not manually publish established packages.

### Task 6. Verify Registry Distributions

Verify successful publication workflows on GitHub Actions.

```bash
VERSION=$(node -p "require('./public/pkg/package.json').version")

cargo info "mandart-core@$VERSION"
cargo info "mandart-cli@$VERSION"
npm view "@denisecase/mandart-wasm@$VERSION" --prefer-online
```

- <https://crates.io/crates/mandart-core>
- <https://crates.io/crates/mandart-cli>
- <https://docs.rs/mandart-core>
- <https://www.npmjs.com/package/@denisecase/mandart-wasm>
- <https://github.com/grandart-studio/mandart-engine-rust/releases>

Never reuse published package versions.

## Only As Needed (delete a tag)

Only delete unpublished development tags.
Never delete or reuse tags corresponding to published registry versions.

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/grandart-studio/mandart-engine-rust/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/grandart-studio/mandart-engine-rust/releases/tag/v0.5.0
[0.4.0]: https://github.com/grandart-studio/mandart-engine-rust/releases/tag/v0.4.0
[0.3.0]: https://github.com/grandart-studio/mandart-engine-rust/releases/tag/v0.3.0
[0.2.0]: https://github.com/grandart-studio/mandart-engine-rust/releases/tag/v0.2.0
[0.1.0]: https://github.com/grandart-studio/mandart-engine-rust/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
