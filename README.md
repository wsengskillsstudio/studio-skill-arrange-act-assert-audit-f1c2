# Arrange-Act-Assert Test Audit

This repository contains an APM skill that audits test files for adherence to the Arrange-Act-Assert (AAA) pattern. AAA is a widely-adopted testing structure that improves readability by clearly separating test setup, execution, and verification phases.

The skill analyzes test code across multiple languages and frameworks, identifies tests with clear, mixed, or unclear AAA structure, and produces a detailed markdown report with actionable refactoring suggestions. It gracefully handles framework-specific idioms (fixtures, mocks, setup hooks) and non-standard test patterns (integration, property-based, snapshot tests) to minimize false positives.

Use this skill during code review, as part of CI pipelines, or when refactoring legacy test suites to improve maintainability and clarity.