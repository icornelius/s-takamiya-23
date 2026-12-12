# Changelog

This Changelog documents substantive changes to the repository contents.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `transcription-takamiya-23.xml`: An `<encodingDesc>` in the `<teiHeader>`, defining the attribute values `tx` (textura) and `ul` (underlined) used in the transcription (6f3a3bd)

### Changed

- `takamiya-23.rnc`: Allow an optional `<encodingDesc>` in the `<teiHeader>` (475f3d9)
- `transcription-takamiya-23.xml`, `takamiya-23.rnc`: Make the `<teiHeader>` conform to TEI P5 (1ec76bb). It no longer has `@type`. `<editionStmt>` holds `<edition>` in place of `<title>`. `<distributor>` precedes `<date>`. `<license>` is spelled `<licence>`. The paragraph in `<sourceDesc>` is divided between `<surrogates>` and `<editorialDecl>`. `<handNotes>` declaring `hand1` and `handx` replaces `<handList>`

### Fixed

- `takamiya-23.rnc`: Allow `<trailer>` only at the end of a `<div1>`, followed by nothing but milestones, forme work or marginalia, as TEI requires (ecda24e)

## [0.2] - 2026-06-10

### Added

- `takamiya-23.rnc`: A RELAX NG schema for validation of `transcription-takamiya-23.xml`
- `validator.py`: A Python script to run the validation
- `CHANGELOG.md`: This changelog

### Changed

- `documentation.md`: Updates and corrections; reference to 2025 *RES* article (9826f24, 4dcd62a)

### Fixed

- `transcription-takamiya-23.xml`: Corrected encoding errors exposed in validation (c4c219a, 58be2c4)

## [0.1] - 2024-10-07

Initial release
