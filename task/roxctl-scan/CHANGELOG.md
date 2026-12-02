# Changelog

<!-- Format guidelines: https://keepachangelog.com/en/1.1.0/#how -->

## 0.2.1

### Changed

- Align step `computeResources` to KONFLUX-14352 policy (mem req=lim, no
  `limits.cpu`). `get-image-manifests` mem req→`512Mi` (match existing lim;
  keep `100m` CPU). `conftest-vulnerabilities` mem req→`2Gi` (match existing
  lim; keep `100m` CPU) — retain configured headroom; fleet P95 is far below
  these lims but policy requires req=lim. Bare steps use `128Mi`/`50m` (above P95; covers ~96MB analyzer peaks).
  Analyzer date 2026-12-01.

## 0.1.2

### Changed

- Same KONFLUX-14352 mem req=lim alignment as 0.2.1 for shared steps
  (`get-image-manifests` `512Mi`/`100m`, `conftest-vulnerabilities` `2Gi`/`100m`,
  bare steps `128Mi`/`50m`). No `get-rhsas` in 0.1. Analyzer date 2026-12-01.

## 0.2

### Added

- Added new result: **ACS_RHSAS** that contains found critical and important CVEs RHSAS
- Added new step: **get-rhsas** fetches all critical and important RHSAs from parsed roxctl-scan output and stores it in the result mentioned above

## 0.1.1

### Changed

- Updated rox-image-scan and exchange-service-account-token steps image to version *4.11.5* by following digest registry.redhat.io/advanced-cluster-security/rhacs-roxctl-rhel9@sha256:98f01d623e119acbbc211bdeb36192b619969aa149d9c66bab8034eeef84c861 

## 0.1

### Added

- Initial version of the `roxctl-scan` task.
