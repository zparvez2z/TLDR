---
source_url: https://refactoring.guru/refactoring/when
author: Refactoring.Guru
date: 04-08-2025
source_type: learning_resource
verified_against_source: true
verified_date: 2026-12-08
verification_scope: Reviewed original source and corrected core claims; examples and interpretive cautions are supplementary learning material.
difficulty: Beginner
---

# When to Refactor

## TL;DR

Refactor when improving structure makes upcoming work easier, especially when duplication becomes recurring.

## Core ideas

The source suggests the rule of three, preparation for new features, bug investigation and code review as opportunities. The rule of three is a heuristic rather than a mandatory threshold.

## Practical learning and cautions

Example: after a third similar validation routine appears, identify shared behavior and extract a helper if the abstraction is genuinely useful. Keep behavior changes separate and avoid unrelated cleanup.

## Related note

[Related reading](how-to-refactor.md)

## Source

https://refactoring.guru/refactoring/when
