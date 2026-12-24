# ci-templates

Repository for storing reusable CI templates and GitHub Actions workflows.

---

## Workflows

### `actionlint.yml`
Reusable workflow to run Actionlint for linting GitHub Actions workflows.

#### Features
- **Workflow Linting**: Uses `actionlint` to static check GitHub Actions workflows.
- **Verified Download**: Downloads the pinned official actionlint binary and verifies its checksum.

#### Example Usage

```yaml
name: Run Actionlint

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  actionlint:
    uses: joeckr/ci-templates/.github/workflows/actionlint.yml@main
```

---

### `ansible-lint.yml`
Reusable workflow to lint and verify Ansible playbooks, roles, and collections using `ansible-lint` and optional `ansible-playbook --syntax-check`.

#### Features
- **Fast Tooling (uv)**: Installs `ansible-lint` (and `ansible-core`) in an isolated temporary virtual environment via `uv` with caching enabled.
- **Galaxy Requirements**: Automatically installs Ansible Galaxy collections/roles from `requirements.yml` or `collections/requirements.yml` (or a custom `requirements-file`).
- **Flexible Linting**: Supports custom `.ansible-lint` configuration files, rule profiles (`min`, `basic`, `moderate`, `safety`, `shared`, `production`), targeted paths, and extra CLI arguments.
- **Explicit Playbook Verification**: Optionally runs `ansible-playbook --syntax-check` against specified playbooks and an inventory file in addition to `ansible-lint`'s built-in syntax checking.

#### Example Usage

```yaml
name: Lint Ansible

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ansible:
    uses: joeckr/ci-templates/.github/workflows/ansible-lint.yml@main
    with:
      working-directory: 'ansible'
      # Optional configurations:
      # profile: 'production'
      # config: '.ansible-lint'
      # requirements-file: 'requirements.yml'
      # playbooks: 'site.yml'
      # inventory: 'inventory/hosts.ini'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `working-directory` | Working directory containing Ansible playbooks, roles, or collections | No | `'.'` |
| `targets` | Optional space-separated list of playbooks, roles, or directories to lint | No | `''` |
| `config` | Optional path to a custom `.ansible-lint` configuration file | No | `''` |
| `profile` | Optional `ansible-lint` rule profile (`min`, `basic`, `moderate`, `safety`, `shared`, `production`) | No | `''` |
| `ansible-lint-version` | Optional `ansible-lint` version to install | No | `''` |
| `python-version` | Python version to set up | No | `'3.12'` |
| `requirements-file` | Optional path to an Ansible Galaxy `requirements.yml` file (auto-detects if omitted) | No | `''` |
| `syntax-check` | Run explicit `ansible-playbook --syntax-check` on playbooks listed in `playbooks` | No | `true` |
| `playbooks` | Optional space- or newline-separated list of playbook paths to verify with `ansible-playbook --syntax-check` | No | `''` |
| `inventory` | Optional inventory file path for `ansible-playbook --syntax-check` | No | `''` |
| `args` | Optional extra arguments to pass to `ansible-lint` | No | `''` |

---

### `arbitre.yml`
Reusable workflow to lint GitHub Actions workflows and Dependabot configuration with Arbitre.

#### Features
- **Workflow Linting**: Checks workflows and Dependabot configuration using Arbitre's default profile.
- **Annotations**: Reports findings directly on GitHub Actions runs.

#### Example Usage

```yaml
name: Run Arbitre

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  arbitre:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/arbitre.yml@main
```

---

### `betterleaks.yml`
Reusable workflow to run Betterleaks for secret detection.

#### Features
- **Config Detection**: Automatically checks for the presence of a `.betterleaks.toml` file in the root of the repository. If found, it uses the provided configuration; otherwise, it runs a full scan with default settings.
- **Secret Scanning**: Downloads the latest Betterleaks binary to explicitly execute full repository scans to detect hardcoded secrets, passwords, and API keys.

#### Example Usage

```yaml
name: Betterleaks Scan

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  betterleaks:
    uses: joeckr/ci-templates/.github/workflows/betterleaks.yml@main
```

---

### `build-oci.yml`
Reusable container build workflow for building and pushing multi-platform container images to GitHub Container Registry (GHCR).

#### Features
- **Standard Image Building**: Provides a straightforward template to build and push an OCI image to GHCR.
- **Multi-Platform Support**: Sets up QEMU and Docker Buildx to build for multiple architectures (default: `linux/amd64,linux/arm64`).
- **Semantic Version Integration**: Designed to be chained with `semantic.yml` to automatically tag images based on semantic version bumps.
- **Cache Safety**: Published images are built without restoring GitHub Actions caches.
- **Dry-Run & PR Safety**: Skips image push on pull requests or when `dry-run: true`.

#### Example Usage

```yaml
name: Build and Push Container Image

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  semver:
    permissions:
      contents: write
    uses: joeckr/ci-templates/.github/workflows/semantic.yml@main
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}

  build:
    needs: semver
    if: needs.semver.outputs.released == 'true'
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
    uses: joeckr/ci-templates/.github/workflows/build-oci.yml@main
    with:
      image: 'my-app'
      version: ${{ needs.semver.outputs.version }}
      # Optional configurations:
      # platforms: 'linux/amd64,linux/arm64'
      # dockerfile: 'Dockerfile'
      # context: '.'
      # registry: 'ghcr.io'
      # dry-run: false
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `image` | Name of the image to build | **Yes** | — |
| `version` | Version tag for the image | **Yes** | — |
| `org` | Name of the org or individual user | No | `${{ github.actor }}` |
| `context` | Build context path | No | `'.'` |
| `dockerfile` | Path to Dockerfile relative to context | No | `'Dockerfile'` |
| `platforms` | Target container platforms | No | `'linux/amd64,linux/arm64'` |
| `registry` | Container registry to push to | No | `'ghcr.io'` |
| `attest` | Generate keyless SLSA build provenance attestation for pushed images | No | `true` |
| `sbom-attest` | Generate and attach a signed CycloneDX SBOM attestation for pushed images | No | `true` |
| `dry-run` | Build images on PR or test without pushing | No | `false` |

---

### `cleanup-ghcr.yml`
Reusable workflow to prune orphaned untagged GHCR container manifests older than `keep-untagged-days` while preserving all tagged manifests and their actively referenced multi-arch child digests.

#### Example Usage
```yaml
jobs:
  cleanup:
    permissions:
      contents: read
      packages: write
    uses: joeckr/ci-templates/.github/workflows/cleanup-ghcr.yml@main
    with:
      package: 'postgres'
      keep-untagged-days: 14
```

---

### `dependabot-auto-merge.yml`
Reusable workflow to automatically merge low-risk Dependabot pull requests (`semver-patch` and/or `github-actions` updates) once CI checks pass, leaving `minor` and `major` updates for manual review. Uses native GitHub auto-merge when branch protection rulesets are active, and safely waits for all sibling check runs to succeed when no blocking ruleset is configured.

#### Example Usage
```yaml
name: Dependabot Auto-Merge

on:
  pull_request_target:  # zizmor: ignore[dangerous-triggers] -- no PR checkout; gated to Dependabot

permissions:
  contents: read

jobs:
  auto-merge:
    if: github.event.pull_request.user.id == 49699333
    permissions:
      contents: write
      pull-requests: write
      checks: read
    uses: joeckr/ci-templates/.github/workflows/dependabot-auto-merge.yml@main
    with:
      allow-patch: true
      allow-ci: true
      merge-method: 'merge'
```

---

### `commitlint.yml`
Reusable workflow to run Commitlint for linting conventional commit messages.

#### Features
- **Commit Linting**: Uses `wagoid/commitlint-github-action` to lint commit messages.
- **Dynamic Fallback Config**: Generates a fallback configuration to disable standard line-length limits for the header, body, and footer, accommodating detailed, longer commit messages without requiring downstream repos to maintain their own configuration.

#### Example Usage

```yaml
name: Run Commitlint

on:
  push:
    branches: [main]
  pull_request:

jobs:
  commitlint:
    uses: joeckr/ci-templates/.github/workflows/commitlint.yml@main
```

---

### `gitleaks.yml`
Reusable workflow to run Gitleaks for secret detection.

#### Features
- **Config Detection**: Automatically checks for the presence of a `gitleaks.toml` file in the root of the repository. If found, it uses the provided configuration; otherwise, it runs a full scan with default settings.
- **Secret Scanning**: Downloads the latest Gitleaks binary to explicitly execute full repository scans to detect hardcoded secrets, passwords, and API keys.

#### Example Usage

```yaml
name: Gitleaks Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  gitleaks:
    uses: joeckr/ci-templates/.github/workflows/gitleaks.yml@main
```

---

### `hadolint.yml`
Reusable workflow to run Hadolint for linting Dockerfiles.

#### Features
- **Dockerfile Linting**: Uses `hadolint/hadolint-action` to lint Dockerfiles and enforce best practices.
- **Configurable**: Supports custom configuration files and severity thresholds.
- **Recursive Scanning**: Optionally scan all Dockerfiles in a repository recursively.

#### Example Usage

```yaml
name: Run Hadolint

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  hadolint:
    uses: joeckr/ci-templates/.github/workflows/hadolint.yml@main
    with:
      dockerfile: 'Dockerfile'
      # Optional configurations:
      # recursive: false
      # failure-threshold: 'info'
      # config: '.hadolint.yaml'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `dockerfile` | Path to the Dockerfile to lint | No | `'Dockerfile'` |
| `recursive` | Lint all Dockerfiles in the repository recursively | No | `false` |
| `failure-threshold` | Fail the pipeline when issues of this severity or higher are found (error, warning, info, style) | No | `'info'` |
| `config` | Path to a custom hadolint config file | No | `''` |

---

### `opentofu-docs.yml`
Reusable workflow to verify that OpenTofu module documentation (`README.md`) is up to date using `terraform-docs`.

#### Features
- **Docs Drift Check**: Fails CI (`fail-on-diff: true`) when module inputs, outputs, providers, or requirements change without updating documentation.
- **Recursive Submodule Support**: Optionally traverses submodules under `recursive-path` (default `modules`) when `recursive: true`.
- **Read-Only & PR Safe**: Runs with minimal `contents: read` permissions and never pushes commits automatically.

#### Example Usage

```yaml
name: OpenTofu Docs Check

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  docs:
    uses: joeckr/ci-templates/.github/workflows/opentofu-docs.yml@main
    with:
      working-dir: '.'
      recursive: true
      recursive-path: 'modules'
      # Optional configurations:
      # output-file: 'README.md'
      # output-method: 'inject'
      # output-format: 'markdown table'
      # config-file: '.terraform-docs.yml'
      # fail-on-diff: true
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `working-dir` | Directory (or comma-separated list of directories) containing OpenTofu modules | No | `'.'` |
| `output-file` | Output documentation file name relative to each module directory | No | `'README.md'` |
| `output-method` | How `terraform-docs` writes output (`inject` or `replace`) | No | `'inject'` |
| `output-format` | Output format for `terraform-docs` (e.g. `markdown table`, `markdown document`) | No | `'markdown table'` |
| `config-file` | Optional path to a `.terraform-docs.yml` configuration file | No | `''` |
| `recursive` | Recursively check documentation for submodules under `recursive-path` | No | `false` |
| `recursive-path` | Subdirectory name to traverse when `recursive` is enabled | No | `'modules'` |
| `fail-on-diff` | Fail the workflow if generated documentation differs from committed files | No | `true` |

---

### `opentofu-lint.yml`
Reusable workflow to lint, format-check, validate, and optionally test OpenTofu manifests and modules.

#### Features
- **Smart Directory Discovery**: Automatically discovers all directories containing `.tf` or `.tofu` files under `working-directory` (or targets a single `module-path`), with support for `exclude-dirs`.
- **Formatting Check**: Runs `tofu fmt -check -diff -recursive` to enforce consistent formatting.
- **Manifest & Module Validation**: Runs `tofu init -backend=false` and `tofu validate` per discovered directory.
- **TFLint Integration**: Runs `tflint` (with automatic `.tflint.hcl` discovery and plugin initialization).
- **Optional OpenTofu Tests**: Can execute `tofu test` in directories containing `*.tftest.hcl` or `*.tftest.tofu` files.

#### Example Usage

```yaml
name: Lint OpenTofu

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  opentofu:
    uses: joeckr/ci-templates/.github/workflows/opentofu-lint.yml@main
    with:
      working-directory: 'modules'
      # Optional configurations:
      # module-path: 'modules/vm'
      # tofu-version: '1.10.0'
      # tflint: true
      # tflint-config: '.tflint.hcl'
      # run-tests: false
      # exclude-dirs: 'examples,scratch'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `working-directory` | Root directory to scan for OpenTofu manifests and modules | No | `'.'` |
| `module-path` | Path to a single OpenTofu directory to check (ignores `working-directory` when set) | No | `''` |
| `tofu-version` | OpenTofu version to install | No | `'latest'` |
| `fmt` | Run `tofu fmt -check -diff -recursive` | No | `true` |
| `validate` | Run `tofu init -backend=false` and `tofu validate` on discovered directories | No | `true` |
| `tflint` | Run TFLint on discovered directories | No | `true` |
| `tflint-version` | TFLint version to install | No | `'latest'` |
| `tflint-config` | Optional path to a custom `.tflint.hcl` config file relative to repo root | No | `''` |
| `run-tests` | Run `tofu test` in directories containing `*.tftest.hcl` or `*.tftest.tofu` files | No | `false` |
| `exclude-dirs` | Optional comma- or newline-separated list of relative directory paths to exclude | No | `''` |

---

### `push-helm-ghcr.yml`
Reusable workflow to lint, package, and push Helm charts to GitHub Container Registry (GHCR) as OCI artifacts.

#### Features
- **Helm OCI Packaging**: Packages charts and pushes them directly to GHCR via native OCI registry support (`oci://ghcr.io/...`).
- **GHCR Owner Lowercasing**: Automatically converts username/org namespace to lowercase to prevent GHCR rejected name errors.
- **Smart Chart Discovery**: Automatically scans a directory (default `chart`) for charts, or targets a specific chart via `chart-path`.
- **External Helm Repositories**: Supports adding external Helm repositories (e.g. Longhorn, Bitnami) via `helm-repos` prior to dependency resolution.
- **DHI OCI Authentication**: Optionally authenticates with `dhi.io` using `dhi-username` and `dhi-token` secrets so `helm dependency build` can pull OCI chart dependencies from Docker Hardened Images (including on pull requests and dry runs).
- **Conditional Dependency Build**: Checks for `Chart.lock` or `dependencies:` in `Chart.yaml` before running `helm dependency build`.
- **Linting & Safety**: Runs `helm lint` by default; automatically operates in dry-run mode on pull requests or when `dry-run: true`.
- **Step Summary**: Emits a markdown table into the GitHub Actions run summary detailing packaged charts and destination OCI URLs.

#### Example Usage

```yaml
name: Publish Helm Chart

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  helm:
    permissions:
      contents: read
      packages: write
    uses: joeckr/ci-templates/.github/workflows/push-helm-ghcr.yml@main
    with:
      charts-dir: 'chart'
      # Optional: specify a single chart instead of scanning
      # chart-path: 'chart/my-app'
      # Optional: add external Helm repositories for chart dependencies
      # helm-repos: |
      #   longhorn https://charts.longhorn.io
      # Optional: test without pushing
      # dry-run: false
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      # Optional: authenticate with dhi.io for oci://dhi.io/... chart dependencies
      # dhi-username: ${{ secrets.DHI_USERNAME }}
      # dhi-token: ${{ secrets.DHI_TOKEN }}
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `chart-path` | Path to a single chart directory (e.g. `chart/my-chart`). If provided, `charts-dir` is ignored | No | `''` |
| `charts-dir` | Directory containing Helm charts relative to repo root | No | `'chart'` |
| `registry` | Container registry to push to | No | `'ghcr.io'` |
| `org` | Organization or user owning the registry namespace | No | `${{ github.repository_owner }}` |
| `subpath` | Optional subpath under registry namespace | No | `'charts'` |
| `helm-version` | Helm version to install | No | `'latest'` |
| `helm-repos` | Optional newline-separated list of Helm repositories to add before dependency build | No | `''` |
| `version` | Optional version override for chart packaging | No | `''` |
| `app-version` | Optional appVersion override for chart packaging | No | `''` |
| `dependency-update` | Run `helm dependency build` prior to packaging | No | `true` |
| `lint` | Run `helm lint` prior to packaging | No | `true` |
| `dry-run` | Package and lint charts without pushing to registry | No | `false` |

#### Secrets
| Secret | Description | Required | Default |
| --- | --- | --- | --- |
| `github-token` | Token for authenticating with the registry | No | `secrets.GITHUB_TOKEN` |
| `dhi-username` | Docker username for authenticating with `dhi.io` to pull OCI chart dependencies | No | `''` |
| `dhi-token` | Docker Personal Access Token for authenticating with `dhi.io` to pull OCI chart dependencies | No | `''` |

---

### `push-tofu-ghcr.yml`
Reusable workflow to validate, package, and push OpenTofu modules to GitHub Container Registry (GHCR) as native OpenTofu OCI module artifacts (`application/vnd.opentofu.modulepkg` / `archive/zip`).

#### Features
- **Enforced `tofu/<platform>` Path Structure**: Published OCI module paths are configurable via `platform` (e.g. `proxmox`, `cloud-run`, `aws`) and optional `subpath`, and always start with `tofu/<platform>/...`.
- **Native OpenTofu OCI Format**: Packages module files into `.zip` archives and pushes via ORAS with `--artifact-type application/vnd.opentofu.modulepkg` and `archive/zip` media type, consumable directly via `source = "oci://ghcr.io/<owner>/tofu/<platform>/<module>?tag=<version>"`.
- **GHCR Owner & Path Lowercasing**: Automatically normalizes owner, platform, subpath, and module names to lowercase to prevent GHCR rejected name errors.
- **Smart Module Discovery**: Scans `modules-dir` (default `modules`) for OpenTofu modules, or targets a single module via `module-path` (with optional `module-name` override).
- **Pre-Publish Verification & Safety**: Runs `tofu fmt -check` and `tofu validate` by default; automatically operates in dry-run mode on pull requests or when `dry-run: true`.
- **Step Summary**: Emits a markdown table into the GitHub Actions run summary with ready-to-use `oci://` OpenTofu module source URLs.

#### Example Usage

```yaml
name: Publish OpenTofu Modules

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  publish-tofu:
    permissions:
      contents: read
      packages: write
    uses: joeckr/ci-templates/.github/workflows/push-tofu-ghcr.yml@main
    with:
      platform: 'proxmox'
      modules-dir: 'modules'
      # Optional: nest under tofu/<platform>/<subpath>/<module>
      # subpath: 'compute'
      # Optional: publish a single module instead of scanning
      # module-path: 'modules/vm'
      # module-name: 'vm'
      # Optional: explicit version (defaults to git tag or 0.0.0-<short-sha>)
      # version: '1.0.0'
      # dry-run: false
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

Consuming a published module in OpenTofu:

```hcl
module "vm" {
  source = "oci://ghcr.io/joeckr/tofu/proxmox/vm?tag=1.0.0"
}
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `platform` | Target platform segment under `tofu/` (e.g. `proxmox`, `cloud-run`, `aws`). Path always starts with `tofu/<platform>` | **Yes** | — |
| `subpath` | Optional additional path segment(s) after `tofu/<platform>` | No | `''` |
| `module-path` | Path to a single OpenTofu module directory (ignores `modules-dir` when set) | No | `''` |
| `module-name` | Optional module name override when publishing a single `module-path` | No | `''` |
| `modules-dir` | Directory containing OpenTofu modules relative to repo root | No | `'modules'` |
| `registry` | Container registry to push to | No | `'ghcr.io'` |
| `org` | Organization or user owning the registry namespace | No | `${{ github.repository_owner }}` |
| `version` | Version tag for the published module(s) (defaults to git tag without leading `v`, or `0.0.0-<short-sha>`) | No | `''` |
| `tag-latest` | Also tag pushed module(s) as `latest` | No | `true` |
| `tofu-version` | OpenTofu version to install for formatting and validation | No | `'latest'` |
| `oras-version` | Optional ORAS CLI version to install | No | `''` |
| `fmt` | Run `tofu fmt -check -diff` prior to packaging | No | `true` |
| `validate` | Run `tofu init -backend=false` and `tofu validate` prior to packaging | No | `true` |
| `dry-run` | Validate and package modules without pushing to registry | No | `false` |

#### Secrets
| Secret | Description | Required | Default |
| --- | --- | --- | --- |
| `github-token` | Token for authenticating with the registry | No | `secrets.GITHUB_TOKEN` |

#### Outputs
| Output | Description |
| --- | --- |
| `packages` | JSON array of packaged module OCI source URLs |
| `version` | Resolved version tag used for packaging and publishing |

---

### `pytest.yml`
Reusable workflow to run Pytest with coverage and test reporting.

#### Features
- **Test Execution**: Runs `pytest` to execute Python tests.
- **Coverage Reporting**: Generates test coverage reports and JUnit XML results.
- **Pull Request Comments**: Automatically comments on pull requests with a detailed coverage report, test statistics, and badges (if enabled and on a pull request).
- **Fast Dependency Installation (uv)**: Optionally uses `uv` for blazing-fast dependency installation, caching, and running tests. Supports `uv.lock`, `pyproject.toml`, and requirements files.
- **Configurable Environment**: Supports specifying the Python version, working directory, requirements file, and extra pytest arguments.

#### Example Usage

```yaml
name: Run Pytest

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  pytest:
    permissions:
      contents: read
      pull-requests: write  # Required to post coverage comments
    uses: joeckr/ci-templates/.github/workflows/pytest.yml@main
    # with:
    #   python-version: '3.11'
    #   working-directory: '.'
    #   requirements-file: 'requirements-dev.txt'
    #   pytest-args: '--cov=src'
    #   coverage-comment: true
    #   enable-uv: false
    # secrets:
    #   github-token: ${{ secrets.GITHUB_TOKEN }}
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `python-version` | Python version to set up | No | `'3.x'` |
| `working-directory` | Working directory for the pytest run | No | `'.'` |
| `requirements-file` | Path to requirements file | No | `'requirements.txt'` |
| `pytest-args` | Arguments to pass to pytest | No | `'--cov=.'` |
| `coverage-comment` | Whether to add a PR comment with coverage results | No | `true` |
| `enable-uv` | Whether to use uv for dependency installation and running pytest | No | `false` |

#### Secrets
| Secret | Description | Required | Default |
| --- | --- | --- | --- |
| `github-token` | GitHub token for adding coverage comments on PRs | No | — |

---

### `ruff.yml`
Reusable workflow to run Ruff for linting Python code.

#### Features
- **Python Linting**: Uses `astral-sh/ruff-action` to lint Python projects with the extremely fast Ruff linter.
- **Configurable**: Easily pass a specific Ruff version or additional arguments to customize the linting behavior.

#### Example Usage

```yaml
name: Run Ruff

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ruff:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/ruff.yml@main
    with:
      # Optional configurations:
      # version: '0.6.5'
      # args: 'check --select I'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `version` | The version of Ruff to install | No | `''` |
| `args` | The arguments to pass to the ruff command | No | `'check'` |

---

### `sbom.yml`
Reusable workflow to generate a Software Bill of Materials (SBOM) for a repository or container image.

#### Features
- **SBOM Generation**: Uses `aquasecurity/trivy-action` to generate an SBOM in various formats (e.g., CycloneDX, SPDX).
- **Flexible Targets**: Can scan either the local filesystem (`scan-type: fs`) or a specified container image (`scan-type: image`).

#### Example Usage

```yaml
name: Generate SBOM

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  sbom:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/sbom.yml@main
    with:
      # Optional configurations:
      # image-ref: ''
      # scan-type: 'fs'
      # format: 'cyclonedx'
      # output: 'sbom.json'
      # skip-setup-trivy: false
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `image-ref` | Image reference to scan | No | `''` |
| `scan-type` | Type of scan (e.g., fs, image) | No | `'fs'` |
| `format` | SBOM format (e.g., cyclonedx, spdx-json, github) | No | `'cyclonedx'` |
| `output` | Output file path for the SBOM | No | `'sbom.json'` |
| `skip-setup-trivy` | Skip Trivy setup | No | `false` |

---

### `semantic.yml`
Reusable workflow for automated Semantic Versioning (SemVer), Conventional Commits analysis, Helm chart metadata synchronization, and GitHub Releases.

#### Features
- **Conventional Commits Analysis**: Automatically determines version bumps (`major`, `minor`, `patch`) from commit history since the last git tag.
- **Helm Chart Metadata Synchronization**: Automatically updates `version` and `appVersion` in `Chart.yaml` using `yq` and commits the changes back to the repository (`[skip ci]`).
- **Automated Tagging & Releases**: Tags the release commit and publishes a GitHub Release with auto-generated categorized release notes.
- **Composable Workflow Outputs**: Emits `version`, `tag`, `bump`, and `released` so downstream workflows (e.g. `push-helm-ghcr.yml`) can immediately consume the new version.
- **Dry-Run & PR Preview**: Operates safely in dry-run mode on pull requests or when `dry-run: true` is provided.

#### Example Usage

##### 1. Standalone Repository Release
```yaml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    permissions:
      contents: write
    uses: joeckr/ci-templates/.github/workflows/semantic.yml@main
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

##### 2. Chained with Helm Chart Publishing (`push-helm-ghcr.yml`)
```yaml
name: Release & Publish Helm Chart

on:
  push:
    branches: [main]

jobs:
  semver:
    permissions:
      contents: write
    uses: joeckr/ci-templates/.github/workflows/semantic.yml@main
    with:
      chart-path: 'chart/my-app'  # Automatically bumps version & appVersion in Chart.yaml
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}

  publish-helm:
    needs: semver
    if: needs.semver.outputs.released == 'true'
    permissions:
      contents: read
      packages: write
    uses: joeckr/ci-templates/.github/workflows/push-helm-ghcr.yml@main
    with:
      chart-path: 'chart/my-app'
      version: ${{ needs.semver.outputs.version }}
      app-version: ${{ needs.semver.outputs.version }}
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `chart-path` | Path to Helm chart directory (e.g. `chart` or `chart/my-app`). If provided, `Chart.yaml` is updated | No | `'chart'` |
| `update-chart-version` | Update the `version` field in `Chart.yaml` | No | `true` |
| `update-chart-app-version` | Update the `appVersion` field in `Chart.yaml` | No | `true` |
| `tag-prefix` | Tag prefix for Git tags (e.g. `v`) | No | `'v'` |
| `initial-version` | Fallback version if no Git tags exist | No | `'0.1.0'` |
| `create-release` | Create a GitHub Release with auto-generated notes | No | `true` |
| `create-tag` | Create and push Git tag | No | `true` |
| `prerelease` | Mark release as prerelease | No | `false` |
| `draft` | Create release as draft | No | `false` |
| `dry-run` | Calculate version and preview without pushing changes | No | `false` |

#### Secrets
| Secret | Description | Required | Default |
| --- | --- | --- | --- |
| `github-token` | Token with `contents: write` permission | No | `secrets.GITHUB_TOKEN` |

#### Outputs
| Output | Description | Example |
| --- | --- | --- |
| `version` | Calculated SemVer version without prefix | `1.2.0` |
| `tag` | Git tag with prefix | `v1.2.0` |
| `previous-version` | Previous version prior to bump | `1.1.1` |
| `previous-tag` | Previous Git tag | `v1.1.1` |
| `bump` | Bump type (`major`, `minor`, `patch`, `none`) | `minor` |
| `released` | Whether a release was published (`true` / `false`) | `true` |

---

### `shellcheck.yml`
Reusable workflow to run ShellCheck for shell script static analysis.

#### Features
- **Shell Script Linting**: Uses `ludeeus/action-shellcheck` to analyze shell scripts and identify syntax issues, semantic problems, and common pitfalls.
- **Configurable Scanning**: Customize the directory to scan, severity threshold, and files to ignore.

#### Example Usage

```yaml
name: Run ShellCheck

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  shellcheck:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/shellcheck.yml@main
    # with:
    #   scandir: '.'
    #   severity: 'style'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `scandir` | Directory to be searched for files | No | `'.'` |
| `format` | Output format (checkstyle, diff, gcc, json, json1, quiet, tty) | No | `'gcc'` |
| `severity` | Minimum severity of errors to consider (error, warning, info, style) | No | `''` |
| `check_together` | Run shellcheck on all files at once | No | `''` |
| `version` | Specify a concrete version of ShellCheck to use | No | `'stable'` |
| `additional_files` | A space separated list of additional filename to check | No | `''` |
| `ignore_paths` | Paths to ignore when running ShellCheck | No | `''` |
| `ignore_names` | Names to ignore when running ShellCheck | No | `''` |

---

### `trivy-image.yml`
Reusable workflow to run Trivy vulnerability scans against a published container image (e.g., on a weekly schedule) and upload SARIF findings to GitHub Advanced Security.

#### Example Usage

```yaml
name: Weekly Image CVE Scan

on:
  schedule:
    - cron: '0 4 * * 1'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  trivy-image:
    permissions:
      contents: read
      packages: read
      security-events: write
    uses: joeckr/ci-templates/.github/workflows/trivy-image.yml@main
    with:
      image-ref: 'ghcr.io/joeckr/postgres:latest'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `image-ref` | Container image reference to scan | **Yes** | — |
| `registry` | Container registry to authenticate against | No | `'ghcr.io'` |
| `trivy-severity` | Vulnerability severities to scan for (comma-separated) | No | `'CRITICAL,HIGH'` |
| `trivy-ignore-unfixed` | Ignore vulnerabilities without an available fix | No | `false` |
| `exit-code` | Exit code when vulnerabilities are found (`'0'` for report-only, `'1'` to fail) | No | `'0'` |

---

### `trivy-config.yml`
Reusable workflow to run Trivy IaC misconfiguration scanning (`scan-type: 'config'`) across OpenTofu, Terraform, Kubernetes, Helm, and Dockerfiles.

#### Features
- **IaC Misconfiguration Scanning**: Scans infrastructure-as-code files for security and compliance misconfigurations using `aquasecurity/trivy-action`.
- **GitHub Advanced Security Integration**: Uploads SARIF results under the `trivy-config` category to surface findings in the GitHub Security tab.
- **Job Summary**: Emits a markdown table into the GitHub Actions run summary detailing detected misconfigurations.
- **Configurable Failure Mode**: Fails on findings by default (`exit-code: '1'`), or can run in report-only mode (`exit-code: '0'`).

#### Example Usage

```yaml
name: Trivy Config Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  trivy-config:
    permissions:
      contents: read
      security-events: write
    uses: joeckr/ci-templates/.github/workflows/trivy-config.yml@main
    with:
      # Optional configurations:
      # scan-ref: '.'
      # trivy-severity: 'CRITICAL,HIGH'
      # exit-code: '1'
      # trivy-config: 'trivy.yaml'
      # skip-dirs: 'examples,tests'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `scan-ref` | Path to scan for IaC misconfigurations | No | `'.'` |
| `trivy-severity` | Misconfiguration severities to scan for (comma-separated) | No | `'CRITICAL,HIGH'` |
| `exit-code` | Exit code when misconfigurations are found (`'1'` to fail, `'0'` for report-only) | No | `'1'` |
| `trivy-config` | Optional path to a custom `trivy.yaml` configuration file | No | `''` |
| `skip-dirs` | Optional comma-separated list of directories to skip during scanning | No | `''` |

---

### `trivy-fs.yml`
Reusable workflow to run Trivy for filesystem vulnerability scanning.

#### Features
- **Filesystem Scanning**: Uses `aquasecurity/trivy-action` to scan the repository filesystem for vulnerabilities and misconfigurations.
- **GitHub Advanced Security Integration**: Uploads SARIF results to surface findings in the GitHub Security tab.
- **Job Summary**: Emits a markdown table into the GitHub Actions run summary detailing the vulnerabilities found.

#### Example Usage

```yaml
name: Trivy FS Scan

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  trivy:
    permissions:
      contents: read
      security-events: write
    uses: joeckr/ci-templates/.github/workflows/trivy-fs.yml@main
    with:
      # Optional configurations:
      # trivy-severity: 'CRITICAL,HIGH'
      # trivy-ignore-unfixed: false
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `trivy-severity` | Vulnerability severities to scan for (comma-separated) | No | `'CRITICAL,HIGH'` |
| `trivy-ignore-unfixed` | Ignore vulnerabilities without an available fix | No | `false` |

---

### `uv-audit.yml`
Reusable workflow to run `uv audit` for identifying known vulnerabilities in dependencies.

#### Features
- **Vulnerability Scanning**: Uses `uv audit` to scan project dependencies for known vulnerabilities.
- **Fast Execution**: Uses `astral-sh/setup-uv` to quickly install `uv` and enable caching.
- **Configurable Directory**: Supports custom working directories for monorepos or subproject structures.

#### Example Usage

```yaml
name: Run UV Audit

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  uv-audit:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/uv-audit.yml@main
    # with:
    #   working-directory: '.'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `working-directory` | Working directory for the uv audit | No | `'.'` |

---

### `uv-lock.yml`
Reusable workflow to verify the integrity of the `uv.lock` file using `uv lock --check`.

#### Features
- **Lockfile Integrity**: Uses `uv` to ensure that the lockfile is up-to-date and consistent with the project's dependencies.
- **Cache Support**: Leverages `astral-sh/setup-uv` for fast execution and caching of uv installations and environments.
- **Configurable Directory**: Supports custom working directories for monorepos or subproject structures.

#### Example Usage

```yaml
name: UV Lockfile Check

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  uv-lock:
    permissions:
      contents: read
    uses: joeckr/ci-templates/.github/workflows/uv-lock.yml@main
    # with:
    #   working-directory: '.'
```

#### Inputs
| Input | Description | Required | Default |
| --- | --- | --- | --- |
| `working-directory` | Working directory for the uv lock check | No | `'.'` |

---

### `zizmor.yml`
Reusable workflow to run Zizmor for workflow security linting.

#### Features
- **Security Linting**: Uses `zizmor` to audit GitHub Actions workflows for security vulnerabilities.
- **GitHub Advanced Security Integration**: Uploads SARIF results to surface findings in the GitHub Security tab.

#### Example Usage

```yaml
name: Run Zizmor

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  zizmor:
    permissions:
      contents: read
      security-events: write
    uses: joeckr/ci-templates/.github/workflows/zizmor.yml@main
```

---

## Local Development & Conventional Commits (`mise` & `hk`)

This repository uses [`mise`](https://mise.jdx.dev/) for environment and tool management, and [`hk`](https://github.com/jdx/hk) (a fast Git hook and check runner configured via `hk.pkl`) to enforce [Conventional Commits](https://www.conventionalcommits.org/) and code quality standards.

### Setup

1. **Install tools using mise**:
   ```bash
   mise install
   ```

2. **Install git hooks**:
   ```bash
   mise run install
   # or directly:
   hk install --mise
   ```

3. **Run checks manually on all files**:
   ```bash
   mise run hk
   # or using the task alias:
   mise run check
   # or directly:
   hk check --all
   ```

### Configured Checks (`hk.pkl`)
- **Conventional Commits**: Validates commit messages via `check_conventional_commit` on `commit-msg`.
- **Branch Protection**: Prevents direct commits to `main` via `no-commit-to-branch` (enforcing feature branches and pull requests).
- **Secret Detection**: Scans for leaked credentials and secrets via `betterleaks`.
- **Workflow Linting**: Static analysis of GitHub Actions workflows, composite actions, and Dependabot configuration via `arbitre`.
- **Security Auditing**: Audits GitHub Actions workflows for security vulnerabilities via `zizmor`.
- **Shell Script Linting**: Analyzes shell scripts for issues and best practices via `shellcheck`.
- **YAML Linting**: Lints YAML files using `yamllint` in strict mode (with line length and formatting rules).
- **TOML Validation & Formatting**: Checks and formats TOML files via `tombi` and `tombi-format`.
- **PKL Validation**: Validates PKL configuration files via `pkl`.
- **JSON & XML Validation**: Verifies JSON and XML structure via `jq` and `xmllint`.
- **Code Hygiene**: Trims trailing whitespace, enforces clean newlines, forbids submodules, and prevents committing large files or merge conflict markers.

### Conventional Commits Format
Commits must follow the Conventional Commits specification:
- `feat: add new feature` -> triggers **minor** release
- `fix: resolve issue` -> triggers **patch** release
- `feat!: breaking redesign` or footer `BREAKING CHANGE:` -> triggers **major** release
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> maintenance changes

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
