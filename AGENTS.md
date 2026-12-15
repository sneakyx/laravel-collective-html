# AGENTS.md

Guidance for coding agents working on this repository.

## Project

Fork of LaravelCollective/html (HTML & Form builders) kept in the original `Collective\Html` namespace for drop-in compatibility. Supports Laravel 11-13 on PHP >= 8.2 (Laravel 13 itself requires PHP >= 8.3).

## Commands

- Install dependencies: `composer install`
- Run tests: `vendor/bin/phpunit`
- `composer validate` before pushing.

Tests bootstrap a raw Illuminate container (`phpunit.php`, Capsule); no full Laravel app or testbench is needed.

## Conventions

- Everything (issues, docs, commits, PRs) in English.
- Never rename the `Collective\Html` namespace - it is the compatibility promise of this fork.
- Composer constraints are explicit OR-lists (`(^11.0|^12.0|...)`); extend the list for a new framework major instead of widening ranges; drop majors that are out of maintenance (Laravel 6-10 were removed in v2.0.0).
- New framework major = minor version bump; the `version` field in composer.json is authoritative.
- Tags, releases and the Packagist publish are done by the maintainer, not by agents.

## Not in the usual docs

- `src/helpers.php` is loaded via composer "files" autoload - do not move or remove it.
- `.travis.yml` and `.scrutinizer.yml` are legacy and inactive.
