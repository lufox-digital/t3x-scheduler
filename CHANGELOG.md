<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Netresearch DTT GmbH -->
# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases before the switch keep their original format below.

## [Unreleased]

## [2.0.2] - 2026-12-09

### Changed

- References to reusable workflows, container images, Renovate presets and the GitHub API name the renamed organisation `lufox-digital`.
- The extension icon is the Lufox head in white on the blue Lufox tile, and its title names the extension and Lufox Digital GmbH. It replaces the Netresearch logo.
- The `@author` and `@see` lines in the file headers of test fixtures name Lufox Digital GmbH and `lufox.de`.
- `Build/Scripts/verify-harness.sh` is re-synced with `verify-harness.sh` from agent-harness-skill v1.11.2. The CaptainHook check reads `composer.json` as JSON and counts a permitted `captainhook/hook-installer` unless `composer.lock` or the installed-package list lacks it, the platform comes from `PLATFORM`, then from the CI variables (`GITHUB_ACTIONS`, `GITLAB_CI`), then from the origin remote's host, then from the CI configuration in the repository, and is GitHub when none of these names one, and the shipped-checkpoint check finds the runner in GitLab `include: local` files and `.gitea/workflows` but not in comments.
- `Build/Scripts/verify-harness.sh` is re-synced with the agent-harness skill's current `verify-harness.sh`. Level 3 now also reports a missing `.harness/checkpoints.yml` (a warning, or a failure when a CI job runs `run-shipped-checkpoints`) and counts an enabled `captainhook/hook-installer` plugin as git-hook auto-setup.
- `ext_emconf.php` names Lufox Digital GmbH as the author company; `ext_emconf.php` and `composer.json` give `rico.sonntag@lufox.de` as the author e-mail address, and the author homepage in `composer.json` is `https://www.lufox.de/`.

# 2.0.1

## BUGFIXES

- Escape the content of `TextAreaField`; a stored value such as `</textarea><b>` closed the textarea and rendered as markup in the scheduler form (#59)
- `FlashMessageTrait::addMessage()` accepts the integer severity its signature declares; it is converted to `ContextualFeedbackSeverity` (an integer outside the enum throws a `ValueError`) instead of raising a `TypeError` (#64)
- A non-scalar submitted value (an array from a multi-select field) reaches the field validator as `null` instead of the string "Array" with a PHP warning (#64)
- `getFieldValue()` throws an `InvalidArgumentException` naming the field when an array value holds anything but integers or strings (#64)
- `AbstractField::getType()` returns `''` for a field subclass that sets no type instead of raising an `Error` (#64)
- Spell "Task execution" correctly in the failure report mail (#59)

## MISC

- Use one extension title in `ext_emconf.php` and `composer.json`, so the TYPO3 Reports "Composer Manifest" check no longer reports a description mismatch (#60)


# 2.0.0

## BREAKING

- Drop TYPO3 v12.4 support; the extension now requires TYPO3 ^13.4 || ^14.3
- `AbstractAdditionalFieldProvider` is deprecated and will be removed together with TYPO3 v14 support, because TYPO3 removes `\TYPO3\CMS\Scheduler\AbstractAdditionalFieldProvider` in v15.0 (use native task types with additional fields via TCA)
- `AbstractAdditionalFieldProvider::$definedFields` and `AbstractField::$value` no longer carry a declaration-time default. Both constructors assign them unconditionally, so subclasses calling `parent::__construct()` are unaffected. A subclass that overrides the constructor **without** calling the parent previously read `[]` resp. `null` and now raises `Error: Typed property ... must not be accessed before initialization`

## FEATURES

- Add TYPO3 v14.3 support

## MISC

- Replace the removed `TYPO3\CMS\Scheduler\Task\Enumeration\Action` with the native `TYPO3\CMS\Scheduler\SchedulerManagementAction` enum
- Send reporting mails via `MailerInterface::send()`; `MailMessage::send()` was removed in TYPO3 v14
- Add a unit and functional test suite based on typo3/testing-framework
- Extend the CI matrix to PHP 8.2-8.5 x TYPO3 13.4/14.3 and enable functional tests


# 1.1.8

## MISC

- Remove strict_types from ext_emconf.php


# 1.1.7

## MISC

- 8b9bf92 Fix phpstan issues, add fractor

## Contributors

- Rico Sonntag

# 1.1.5

## MISC

- 521684b Allow objects as value in field configuration
- 411778a Use constant instead of string value
- 1013e70 Update actions/checkout action to v5
- c4622cd Add renovate.json

## Contributors

- Rico Sonntag
- renovate[bot]

# 1.1.4

## MISC

- 777aded Update dev tools
- 335c88b Fix phpstan-baseline command
- f47098e Add github ci configuration

## Contributors

- Rico Sonntag

# 1.1.3

## MISC

- 5bf7eb9 Update README

## Contributors

- Rico Sonntag

# 1.1.2

## MISC

- 3018cdc Add CI test for PHP 81

## Contributors

- Rico Sonntag

# 1.1.1

## MISC

- ed8d3b6 Update code analysis scripts

## Contributors

- Rico Sonntag

# 1.1.0

## MISC

- 7ccc67d Add MultiSelect field

## Contributors

- Rico Sonntag

# 1.0.1

## MISC

- 1532ab1 Update rector configuration
- 6811d8a Update phpstan configuration

## Contributors

- Rico Sonntag

# 1.0.0

## MISC

- 9795f8b Initial commit

## Contributors

- Rico Sonntag

