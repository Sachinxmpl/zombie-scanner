# Changelog

All notable changes to this project are listed here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Before 1.0, the JSON
output's `schema_version` is what tells you whether scripts will keep working.

## [0.4.1] - 2026-12-20

A security rebuild. Nothing about scanning, output or permissions changed.

### Security

- Built with Go 1.27.5. The v0.4.0 binaries were built with Go 1.27.4, which
  has six known standard-library vulnerabilities (GO-2026-7037, GO-2026-7038,
  GO-2026-7039, GO-2026-7049, GO-2026-7051, GO-2026-7052) in `net/http`,
  `mime/multipart` and `encoding/json`. If you installed with `go install`,
  you built it with your own Go toolchain and are unaffected if that is 1.27.5
  or later.

### Changed

- Updated dependencies: AWS SDK for Go v2, `charmbracelet/lipgloss` 1.1.1,
  `golang.org/x/term` 0.49.0.

## [0.4.0] - 2026-11-13

### Added

- When an AWS call fails, the report now says which checks it affects, e.g.
  `missing permission: elasticloadbalancing:DescribeTags (us-east-1) · affects elb-idle`.
  The JSON gains an `affects` list on each error.
- `eip-unassociated` now also finds Elastic IPs on a network interface that is
  attached to nothing (MEDIUM, since a spare failover interface looks the
  same). Addresses on instances, NAT gateways and load balancers are not
  affected. ([#45](https://github.com/Sachinxmpl/zombie-scanner/issues/45))
- Install with Homebrew: `brew install --cask sachinxmpl/tap/zombie-scanner`.
  ([#66](https://github.com/Sachinxmpl/zombie-scanner/issues/66))

### Changed

- The report counted each failed AWS call once per region, so one missing
  permission across 17 regions showed as "17 checks skipped". It now says
  "1 AWS call failed; some results may be missing". The same wording is used
  in the Markdown summary, the `--strict` error and the GitHub Action warning.
- With `--only` or `--skip`, a failed AWS call that only unselected checks use
  is no longer reported, and no longer fails `--strict`. Failures that stop a
  whole account or region from being scanned are always reported.
- Building from source now needs Go 1.26 or later (a dependency requires it).
- Prices are updated to AWS list prices of November 2026.
- With `--only` or `--skip`, the tool no longer calls AWS for checks you didn't
  choose. Scans are faster, and a policy from `iam-policy --only` is enough.

### Fixed

- The example workflow no longer shows a second, confusing error
  (`Input required and not supplied: path`) when the AWS login fails, and uses
  current versions of its actions. The README now shows how to set up the AWS
  role it logs in with.
- If the load balancer tags couldn't be read, `elb-idle` showed load
  balancers tagged `zombie-scanner:keep`. It now skips them and the report
  says which permission is missing.
- `zombie-scanner version` printed `0.3.0 (none)` after `go install`. It now
  prints `0.3.0`.
- The `zombie-scanner:keep` tag had no effect on `kms-key-disabled`, because
  key tags were never read. They are now. A key whose tags can't be read is
  not shown, report mentions that.
- The keep tag had no effect on `ecr-untagged` either. Images can't carry AWS
  tags, so the tool now reads the repository's tags: tag a repository
  `zombie-scanner:keep` to hide its images.

### Permissions
New read-only permissions. If you wrote your own IAM policy, add them, or
regenerate it with `zombie-scanner iam-policy`. Without them the checks that
need them are skipped with a note, and the others still run.

```
ec2:DescribeNetworkInterfaces
kms:ListResourceTags
ecr:ListTagsForResource
```

## [0.3.0] - 2026-10-27

**Your own prices, a run-time read-only guard, and zthree fixes.**

### Added

- `--rates <file>` (also `ZOMBIE_SCANNER_RATES` and `rates:` in the config
  file) replaces built-in prices with your own, e.g. after a discount. List
  only the prices that differ. A misspelt key or a negative price is an error.
  The report says which prices were used: a new `prices` field in the JSON
  (nothing removed, so `schema_version` is still `"1"`) and a note in the
  footer.

### Security

- The tool now refuses any AWS call that isn't a `Describe`, `Get` or `List`
  while it runs, before anything is sent. Until now this was only checked in
  CI. `sts:AssumeRole`, used by `--accounts`, is the one exception.

### Fixed

- Dollar amounts in the JSON report are rounded to cents (`1.64` instead of
  `1.6400000000000001`).
- `--all-regions` failed with "if any flags in the group [region all-regions]
  are set…" when the config file or `ZOMBIE_SCANNER_REGION` set a region. That
  region is now only the starting region. Typing `--region` and `--all-regions`
  together is still an error.
- `instance-stopped` now adds the cost of Elastic IPs attached to a stopped
  instance ($3.65/month each). Before, it counted only the disks. A stopped
  instance with no disks but an Elastic IP is now reported too.

## [0.2.0] - 2026-10-23

**Twelve checks, ways to hide what you want to keep, several accounts at once,
and a GitHub Action.**

### Added

**Six new checks** (six became twelve):

- **`rds-stopped`** (HIGH): stopped databases. Storage keeps billing while they
  are stopped, and AWS restarts them by itself after 7 days. The finding says
  when.
- **`rds-idle`** (MEDIUM): running databases nothing has connected to. If the
  tool has no price for the database type, or it's Oracle or SQL Server, it says
  so instead of guessing.
- **`efs-unused`** (HIGH): file systems no server can reach. Priced from the
  exact size AWS reports for each storage tier.
- **`kms-key-disabled`** (HIGH): disabled encryption keys you created, $1/month
  each. Keys AWS manages, and keys already scheduled for deletion, are skipped.
- **`rds-snapshot-aged`** (LOW): old manual database snapshots. Automatic ones
  expire by themselves, so they are skipped.
- **`ecr-untagged`** (LOW): old untagged container images. MEDIUM if the image
  was last pulled long ago. No pull on record doesn't count as "never pulled",
  because ECR hasn't always recorded pulls.

If one KMS key or ECR repository can't be read (for example, its own policy
blocks the tool), the others are still checked and the report says how many
were skipped.

**Three ways to hide what you want to keep:**

- **The `zombie-scanner:keep` tag.** Tag a resource and it stops showing. Any
  value works; use it to write why. Change the tag with `--keep-tag`, or show
  everything with `--no-keep-tag`.
- **A `.zombie-scanner.yaml` file** with your settings and ignore rules. Each rule
  matches on `id`, `detector` or `region` and needs a `reason`. Rules that match
  nothing are reported, and a misspelt setting is an error.
- **`--tf-state`** hides everything your Terraform state manages, leaving what
  nobody owns.

Hidden findings are always counted in the report, e.g. "3 hidden by --min-cost".

**More accounts, more output formats:**

- **`--accounts` and `--role-name`** scan several accounts in one run by assuming a
  read-only role in each. The report gets an Account column. An account that
  can't be reached is reported as a skipped check; the rest still run.
  `zombie-scanner iam-policy --assume-role` prints the permission your own login
  needs to assume those roles. The JSON report gains an `accounts` list, and each
  error an `account`. Nothing was renamed or removed, so `schema_version` is
  still `"1"`.
- **`--output markdown`** for GitHub job summaries and PR comments. Long reports
  are cut to 100 rows and say so; the totals stay correct.
- **`zombie-scanner render`** prints a saved JSON report as a table, JSON or
  Markdown, without calling AWS.
- **A GitHub Action** (`uses: Sachinxmpl/zombie-scanner@v0.2.0`). It checks the
  download's checksum and build attestation before running it. A full weekly
  example is in `docs/examples/scheduled-scan.yml`.

### Fixed

- `--idle-window-days 0` (or a negative `--stopped-days` or `--snapshot-age-days`)
  started the scan and then failed partway through. Bad values are now rejected
  before anything is sent to AWS.

### Security

- CI now also checks that only the `awsapi` package can assume roles, and that
  no EFS, KMS or ECR write call appears in the code.

### Permissions

Eight new read-only permissions. If you wrote your own IAM policy, add these, or
regenerate it with `zombie-scanner iam-policy`:

```
ecr:DescribeImages                       kms:DescribeKey
ecr:DescribeRepositories                 kms:ListKeys
elasticfilesystem:DescribeFileSystems    rds:DescribeDBInstances
elasticloadbalancing:DescribeTags        rds:DescribeDBSnapshots
```

Without them the new checks are skipped with a note, and the old ones still run.

## [0.1.1] - 2026-09-04

### Fixed

- `zombie-scanner version` printed `dev (none)` after `go install`. It now reads
  the version Go stores in the binary.
- The Linux package install commands now use the right download links.

## [0.1.0] - 2026-09-04

First release. Six checks (`ebs-unattached`, `eip-unassociated`,
`instance-stopped`, `nat-idle`, `elb-idle`, `snapshot-aged`), table and JSON
output, several regions at once, confidence levels, a generated IAM policy, and
signed releases. Read-only, and checked in CI.

[Unreleased]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/Sachinxmpl/zombie-scanner/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Sachinxmpl/zombie-scanner/releases/tag/v0.1.0
