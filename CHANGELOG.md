# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5

## v1.9.4

- chore: update github.com/bborbe/collection to v1.21.12, github.com/bborbe/errors to v1.7.3, github.com/bborbe/k8s to v1.17.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v1.9.3

- chore: update Go to 1.27.5 and github.com/bborbe/collection to v1.21.10, github.com/bborbe/errors to v1.7.2, github.com/bborbe/k8s to v1.17.1, github.com/onsi/ginkgo/v2 to v2.35.0, k8s.io/apimachinery to v0.39.0-alpha.0, k8s.io/client-go to v0.39.0-alpha.0

## v1.9.2

- chore: update github.com/bborbe/collection to v1.21.9, github.com/bborbe/errors to v1.7.1, github.com/bborbe/k8s to v1.16.2

## v1.9.1

- chore: remove stale vulnerability ignore IDs that no longer apply (govulncheck, trivy)

## v1.9.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.8.25

- chore: update Go to 1.27.4

## v1.8.24

- chore: update github.com/bborbe/collection to v1.21.6, github.com/bborbe/errors to v1.6.6, github.com/bborbe/k8s to v1.14.32, github.com/onsi/ginkgo/v2 to v2.34.0, k8s.io/apimachinery to v0.38.0-beta.0, k8s.io/client-go to v0.38.0-beta.0

## v1.8.23

- chore: update github.com/bborbe/collection to v1.21.4, github.com/bborbe/errors to v1.6.5, github.com/bborbe/k8s to v1.14.24, sigs.k8s.io/structured-merge-diff/v7 to v7.0.1

## v1.8.22

- chore: update Go to 1.27.3 and github.com/bborbe/collection to v1.21.3

## v1.8.21

- chore: update github.com/bborbe/collection to v1.21.2, github.com/bborbe/errors to v1.6.3, github.com/bborbe/k8s to v1.14.23, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, k8s.io/apimachinery to v0.38.0-alpha.2, k8s.io/client-go to v0.38.0-alpha.2

## v1.8.20

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v1.8.19

- chore: update Go to 1.27.2 and github.com/bborbe/collection to v1.21.0, github.com/bborbe/k8s to v1.14.20, k8s.io/apimachinery to v0.38.0-alpha.1, k8s.io/client-go to v0.38.0-alpha.1

## v1.8.18

- chore: update Go to 1.27.1 and github.com/bborbe/collection to v1.20.26, github.com/bborbe/errors to v1.6.1, github.com/bborbe/k8s to v1.14.19

## v1.8.17

- chore: update github.com/bborbe/k8s to v1.14.17, github.com/onsi/gomega to v1.43.0, k8s.io/apimachinery to v0.37.0, k8s.io/client-go to v0.37.0

## v1.8.16

- chore: update github.com/bborbe/collection to v1.20.25, github.com/bborbe/errors to v1.6.0, github.com/bborbe/k8s to v1.14.16

## v1.8.15

- chore: update go module dependencies

## v1.8.14

- chore: update Go to 1.27.0 and update dependencies
- chore: Run gofmt -w last in the `format` target so golines wrapping is normalized before the gofmt lint check
- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 in tools.env (Go 1.27 toolchain compatibility)

## v1.8.13

- update Go to 1.26.6 and update dependencies (bborbe/math, bborbe/parse, bborbe/run, bborbe/validation, golang.org/x/mod, golang.org/x/tools)

## v1.8.12

- update Go to 1.26.5 and update dependencies (bborbe/collection, bborbe/errors, bborbe/k8s, bborbe/math, bborbe/parse, bborbe/run, bborbe/time, bborbe/validation, fxamacker/cbor, getsentry/sentry-go, go-openapi, golang.org/x/*, k8s.io/*)

## v1.8.11

- fix: make the malformed-kubeconfig spec environment-aware so the suite passes both inside and outside a Kubernetes pod

## v1.8.10

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.8.9

- Bump go.mod dependencies (collection, errors, k8s, math, parse, run, time, validation)
- Bump structured-merge-diff to v6.4.2
- Bump sentry-go to v0.47.0
- Bump go toolchain to 1.26.5

## v1.8.8

- Bump github.com/bborbe/k8s to v1.14.4
- Bump github.com/bborbe/time, math, parse, validation dependencies
- Bump k8s.io/apiextensions-apiserver to v0.36.2

## v1.8.7

- Bump github.com/bborbe/collection to v1.20.15
- Bump github.com/bborbe/errors to v1.5.15
- Bump github.com/bborbe/run to v1.9.28 (indirect)

## v1.8.6

- bump k8s.io dependencies to v0.36.2 (apimachinery, client-go, api)
- bump onsi/ginkgo to v2.32.0 and onsi/gomega to v1.42.1
- bump golang.org/x/* dependencies
- bump bborbe/collection, bborbe/run, getsentry/sentry-go

## v1.8.5

- bump go 1.26.3 → 1.26.4
- bump k8s.io/apimachinery+client-go+api+apiextensions v0.36.0 → v0.36.1
- bump onsi/ginkgo v2.28.3 → v2.29.0, gomega v1.40.0 → v1.41.0
- bump golang.org/x/net+sys+term+text for vuln fixes
- drop standalone errcheck/gosec targets; inline into golangci-yml

## v1.8.4

- bump go 1.26.2 → 1.26.3
- bump bborbe/collection v1.20.11 → v1.20.12
- bump bborbe/errors v1.5.11 → v1.5.13
- bump sigs.k8s.io/structured-merge-diff/v6 v6.3.2 → v6.4.0

## v1.8.3

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 301 to 77 lines

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## v1.8.2

- Bump bborbe/collection, errors, k8s dependencies
- Upgrade golangci-lint v2.11.4, counterfeiter v6.12.2, go-modtool v0.7.1
- Update Go toolchain to 1.26.2
- Add vuln ignore entries for bbolt and aws-sdk-go-v2 CVEs
- Improve vulncheck Makefile target with JSON filtering

## v1.8.1

- Update numerous indirect dependencies (docker, containerd, opentelemetry, go-openapi, moby/buildkit)
- Add replace directives for denis-tingaikin/go-header and opencontainers/runtime-spec
- Add go-openapi/swag sub-packages
- Remove josharian/intern and mailru/easyjson indirect deps

## v1.8.0

- upgrade k8s dependencies from v0.33 to v0.35
- migrate structured-merge-diff from v4 to v6
- add GetKind, GetAPIVersion, GetNamespace, IsApplyConfiguration methods to apply config types
- NewTypeConverter now returns managedfields.TypeConverter interface instead of concrete type
- update bborbe/* and other indirect dependencies

## v1.7.6

- chore: verified all tests pass, linting succeeds, and project meets Definition of Done criteria

## v1.7.5

- upgrade golangci-lint from v1 to v2
- standardize Makefile: add .PHONY declarations, multiline trivy, mocks mkdir
- update .golangci.yml to v2 format
- setup dark-factory config

## v1.7.4

- go mod update

## v1.7.3

- Update Go to 1.26.0

## v1.7.2

- Update Go to 1.25.7
- Update testing dependencies (ginkgo v2.28.1, gomega v1.39.1)
- Update bborbe dependencies (errors, k8s, math, parse, time, validation)
- Update various indirect dependencies for security and bug fixes

## v1.7.1

- Update Go to 1.25.5
- Update golang.org/x/crypto to v0.47.0
- Update dependencies

## v1.7.0

- update go and deps

## v1.6.1

- Add mock generation for KafkaV1beta2Interface and KafkaTopicInterface
- Consolidate mock type aliases into strimzi_mocks.go
- Improve code organization with proper GoDoc comments

## v1.6.0

- Add golangci-lint configuration and linting to build pipeline
- Enhance CI workflow with Trivy security scanning
- Update Go version to 1.25.2
- Add comprehensive security checks (gosec, osv-scanner, trivy)
- Integrate golines for improved code formatting
- Improve code readability with better line wrapping
- Update dependencies to latest versions

## v1.5.5

- Enhance README.md with library documentation
- Add detailed GoDoc comments to main functions and interfaces

## v1.5.4

- add mock for StrimziClientset 

## v1.5.3

- update dependencies to latest versions
- update Go to 1.24.5
- add license headers 
- regenerate mocks with latest counterfeiter

## v1.5.2

- add tests

## v1.5.1

- ignore claude files
- add make deps
- add tests

## v1.5.0

- update k8s generate
- go mod update

## v1.4.0

- remove vendor
- go mod update

## v1.3.1

- return versioned.Interface

## v1.3.2

- return *versioned.Clientset

## v1.3.0

- add strimzi k8s clientset

## v1.2.2

- go mod update

## v1.2.1

- Update to k8s 1.29

## v1.1.0

- Add topic deployer

## v1.0.0

- Initial Version
