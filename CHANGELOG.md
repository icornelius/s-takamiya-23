# Changelog

This Changelog documents substantive changes to the repository contents.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `transcription-takamiya-23.xml`: An `<encodingDesc>` in the `<teiHeader>`, defining the attribute values `tx` (textura) and `ul` (underlined) used in the transcription (6f3a3bd)

### Changed

- `takamiya-23.rnc`: Allow an optional `<encodingDesc>` in the `<teiHeader>` (475f3d9)

## [0.2] - 2026-06-10

### Added

- `takamiya-23.rnc`: A RELAX NG schema for validation of `transcription-takamiya-23.xml`
- `validator.py`: A Python script to run the validation
- `CHANGELOG.md`: This changelog

### Changed

- `documentation.md`: Updates and corrections; reference to 2025 *RES* article (9826f243891225e0dbe477342eed127fa4ef4ed0, 4dcd62a178d8ae2c08d9fc2294d7b182cffb6363)

### Fixed

- `transcription-takamiya-23.xml`: Corrected encoding errors exposed in validation (c4c219a81ac63a21ffaeccff802e8e1fb887f168, 58be2c4255f32260ba33bdf1cca6284f53e6da08)

## [0.1] - 2024-10-07

Initial release
