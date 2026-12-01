# Changelog

All notable changes to this project will be documented in this file.

## 3.0.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 3.0.0 - 2026-11-18

First release of filament-quebec-requests, the Filament panel for the requests of laravel-quebec-requests: access, portability, rectification, deletion, de-indexation and automated decisions, verified first, answered within 30 days, refusals pointing to the CAI.

## [Unreleased]
