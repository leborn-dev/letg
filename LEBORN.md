# About this fork

`LeTG` is a [Leborn](https://github.com/leborn-dev) fork of [TurboGears](https://github.com/TurboGears/tg2).

## Why this fork exists

TurboGears development has slowed considerably. We aim to keep it alive while providing AI-assisted migration tools to FastAPI for users ready to move on.

## What we are doing

This fork goes through 5 phases:

- **Phase A: Setup and Analysis** - Docker dev environment, codebase overview, dependency status, compatibility issues
- **Phase B: Python 3.11+ compatibility** - Make the codebase run on Python 3.11+
- **Phase C: Modernize core dependencies** - Update EOL dependencies to current versions
- **Phase D: Tests and CI** - Test coverage and matrix CI on GitHub Actions
- **Phase E: AI-native rebirth and v0.1.0 release** - AI-assisted TurboGears -> FastAPI migration tool with automatic Pydantic model generation.

## Status

This is an **early-stage** fork. The repository was initialized on 2026-05-02 with a full mirror of the upstream codebase. Modernization and Leborn-specific features are tracked in [Issues](../../issues).

Estimated duration to v0.1.0: **1 week** (with Claude Code-augmented development).

## Original project

- Name: TurboGears
- Repository: https://github.com/TurboGears/tg2
- License: MIT

This fork retains all upstream commit history (see `git log`). Original maintainers and contributors are credited in commit metadata. See `NOTICE` for the formal attribution.

## About Leborn

[Leborn](https://github.com/leborn-dev) is an initiative to revive popular but stalled open-source projects with AI-native enhancements designed for the 2026 era of software. Leborn is sponsored and operated by [LLL Sdn Bhd](https://lll.dev) (Malaysia).

The name "Leborn" is from "Reborn" with the R replaced by L (for LLL).

## License

This fork retains the original MIT license. See `LICENSE`.
