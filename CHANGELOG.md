# Changelog

All notable changes to the calculate-targeted-coverage pipeline.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update release action to use GitHub App

## [3.1.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [3.1.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [3.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [2.3.2] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [2.3.1] - 2026-10-06

### Changed

- Update module submodule with CRAM validation handling

## [2.3.0] - 2026-08-28

### Changed

- Tar process logs on success

## [2.2.1] - 2026-07-09

### Changed

- Specify usage of `/tmp` for temp dir for `sort`

## [2.2.0] - 2026-07-08

### Added

- Add Singularity containerization profile

## [2.1.0] - 2026-05-29

### Changed

- Update `pipeval_version` from `4.0.0-rc.2` to `5.2.0`
- Use `methods.setup_process_afterscript()` for process logs

### Removed

- Usage of `addParams`

## [2.0.0] - 2026-04-23

### Added

- Add containerization profiles

### Changed

- Update Nextflow configuration test workflows
- Update README Performance Validation and References section
- Remove unused docker image for bedr
- Update metadata description to match repo description
- Update documentation of utility script for joining per-sample outputs
- Use `TheBoutrosLab` submodules
- Update Picard to `v3.4.0`
- Update SAMtools to `v1.23`
- Update BEDtools to `v2.31.1`

## [1.1.0] - 2024-03-28

### Added

- Compressed output for the expanded set of target intervals

## [1.0.0] - 2024-03-27

### Added

- Add workflow to generate SVG images from embedded PlantUML source
- Add workflow to build and deploy documentation to GitHub Pages
- Add workflow to run Nextflow configuration regression tests
- Add NFTest infrastructure and test cases
- Add one Nextflow regression test
- Add Plant UML diagram for pipeline workflow
- Add parameter validation schema

### Changed

- Update CI/CD workflow to use current image
- Update samtools depth default output options
- Update filenames to standardized format

## [1.0.0-rc.2] - 2024-02-14

### Changed

- Update pipeline name to match Boutros Lab standards

## [1.0.0-rc.1] - 2024-01-09

### Added

- Add `get_depth_samtools.nf` module
- Add `merge_intervals_bedtools.nf` module
- Add `depth_to_bed.nf` module
- Add preliminary configs
- Add main workflow
- Add `run_HS_metrics.nf` module
- Add parameters for providing extra arguments to process tools
- Add option to include target and bait bed files or interval target files
- Add external script for joining single sample outputs
- Add module process to generate interval list from bait bed
- Add conditional logic to take target bed with bait bed and/or pre-built interval lists for targets and/or baits
- Add workflow for calculating coverage at select off-target loci
- Add workflow for creating a new interval file with target intervals merged with coverage-enriched off-target dbSNP sites.
- Add flow diagram of pipeline steps.
- Add checksum creation
- Add resource allocation for all processes in all partition types
- Add pipeline release github workflow

### Changed

- Update manifest
- Update `metadata.yaml`
- Update output directory structure according to lab standards
- Update workflow to accept external bait file.
- Update docker container registry to <http://ghcr.io/uclahs-cds>
- Add coverage cap parameter to `CollectHsMetrics` command
- Add default parameter definitions for coverage cap and external bait file
- Update template.config for target bed +/- bait bed, bait interval list, or target interval list
- Update default parameters.
- Update `methods.config` to match current template and use external module.

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v1.0.0-rc.2...v1.0.0
[1.0.0-rc.1]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/releases/tag/v1.0.0-rc.1
[1.0.0-rc.2]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v1.0.0-rc.1...v1.0.0-rc.2
[1.1.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v1.0.0...v1.1.0
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v1.1.0...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.0.0...v2.1.0
[2.2.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.1.0...v2.2.0
[2.2.1]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.2.0...v2.2.1
[2.3.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.2.1...v2.3.0
[2.3.1]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.3.0...v2.3.1
[2.3.2]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.3.1...v2.3.2
[3.0.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v2.3.2...v3.0.0
[3.1.0]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v3.0.0...v3.1.0
[3.1.1]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v3.1.0...v3.1.1
[unreleased]: https://github.com/TheBoutrosLab/pipeline-calculate-targeted-coverage/compare/v3.1.1...HEAD
