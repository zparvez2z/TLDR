# Software Engineering Learning Path

This guide organizes the 10 source-reviewed Software Engineering notes in TLDR into a practical study order. It is a reading guide, not an additional knowledge note.

**Review status (2026-12-08):** 10 notes with source-review metadata; no unresolved notes in this category after removal of the duplicate UALA entry.

## How to study

Read one note, explain its core idea in your own words, complete a small exercise, and connect it to the next topic. The first three sections are foundations; the final section is optional research reading.

## 1. Python foundations

1. [About Python](about-python-programming-language.md) — Understand Python, its ecosystem, standard library and common applications.

2. [The Python Tutorial: Learning Roadmap](the-python-tutorial.md) — Follow the official tutorial if you already know basic programming; practice syntax, functions, modules, exceptions and classes.

## 2. Maintainable software and refactoring

3. [Technical Debt](technical-debt.md) — Recognize the future maintenance cost of shortcuts and prioritize repayment.

4. [When to Refactor](when-to-refactor.md) — Identify useful opportunities for restructuring rather than refactoring indiscriminately.

5. [How to Refactor](how-to-refactor.md) — Make small, behavior-preserving changes with tests as a safety net.

## 3. Software quality and testing

6. [Four Levels of Software Testing](levels-of-testing-quality-assurance.md) — Distinguish unit, integration, system and acceptance tests.

7. [Software Testing Life Cycle (STLC)](software-testing-life-cycle-stlc.md) — Understand requirements, planning, case design, setup, execution and closure.

8. [Software Testing Process: Methods and Stages](software-testing-process-methods-and-stages.md) — Choose appropriate testing methods and functional/non-functional checks based on risk.

## 4. Advanced AI-assisted software engineering research

9. [Harness Handbook: Behavior-Guided Agent Harness Maintenance](harness-handbook-evolving-agent-harnesses.md) — Study behavior-centric code navigation and edit planning for evolving agent harnesses.

10. [InteractWeb-Bench: Interactive Website Generation](interactweb-bench-escaping-blind-execution-website-generation.md) — Study clarification and visual verification in interactive website generation.

## Suggested routes

- **Learn Python:** About Python → Python Tutorial → a small Python project.
- **Improve existing code:** Technical Debt → When to Refactor → How to Refactor → Four Levels of Software Testing.
- **Build a quality workflow:** Four Levels of Software Testing → STLC → Testing Process → apply the methods to a real feature.
- **Explore AI coding agents:** finish the foundations, then read Harness Handbook and InteractWeb-Bench; continue with [Machine Learning agent research](../Machine-Learning/README.md).

## Practical mini-project

Build a small Python program that reads a CSV file and validates rows. Separate parsing and validation into functions; write unit tests for invalid input, an integration test for file processing, and an acceptance checklist. Refactor duplicated logic without changing expected output. Document the trade-offs and remaining technical debt.

## Topics to add later

Git and code review, CI/CD, packaging and dependency management, design principles, architecture patterns, debugging, observability and secure development. These are suggested coverage gaps, not existing notes.

## Maintenance

Verify new notes against their original sources, distinguish source claims from learning examples, avoid duplicate summaries, and keep this index aligned with the actual notes. Research findings should include their evaluation scope and limitations.
