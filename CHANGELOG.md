# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Track installed binaries in `installed_binaries_file` and delete binaries from `local_bin_dir` that were removed from the `binaries` list

### Fixed

- Check mode (`--check`) no longer fails when `temp_dir` does not exist yet: extraction and the copy to `local_bin_dir` are skipped until a real run has created the directory

## [1.0.0] - 2021-09-11

- **Breaking Change**

### Added

- Add data structure `binaries` to describe applications to install

### Changed

- Major rework based on the ideas of [gleichda](https://github.com/gleichda) - Big Thanks!
- Slim down tasks by introducing a loop to handle all applications
- Rework molecule test case
- Reworked testinfra test case
- Clean up empty folders
