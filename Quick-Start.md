# Quick Start

## Introduction

KronForge provides reusable engineering knowledge that can be applied to new and existing software projects without requiring a specific programming language, AI model, or infrastructure.

This guide explains how to start using KronForge with minimal configuration.

## Prerequisites

To begin, you need:

- A new or existing software project.
- Access to its source code and documentation.
- An AI assistant or coding agent capable of reading Markdown, if using AI-assisted workflows.
- A clearly defined engineering objective.

KronForge's documentation-based workflow does not require installing a runtime, configuring an API key, or deploying additional infrastructure.

## Step 1 — Define Your Objective

Identify the engineering problem you want to solve.

Examples:

- Audit an existing repository.
- Improve software architecture.
- Establish a GitFlow strategy.
- Implement automated testing.
- Improve security and privacy.
- Reduce technical debt.
- Prepare a repository for AI agents.
- Improve documentation.
- Establish CI/CD workflows.
- Evaluate production readiness.

## Step 2 — Explore the Engineering Library

Visit the [KronForge Portal](https://blandskron.github.io/KronForge/) or explore the [Engineering Library](https://github.com/Blandskron/KronForge/tree/main/library).

Select an engineering asset according to your objective.

Available asset categories include:

- Prompts.
- Skills.
- Protocols.
- Knowledge assets.
- Workflows.
- Integration guidance.

Review the asset's purpose, prerequisites, constraints, and expected outcomes.

## Step 3 — Provide Context

Open the target project with your preferred AI assistant or coding agent.

Provide the selected KronForge asset together with relevant project context.

For example:

> Analyze the current repository using the selected KronForge engineering asset. Identify existing conventions, architectural constraints, risks, and improvement opportunities. Produce an evidence-based implementation plan. Do not modify the project until the plan has been approved.

## Step 4 — Audit the Project

The agent should inspect the actual project before proposing changes.

The audit should identify:

- Current architecture.
- Technologies and dependencies.
- Existing documentation.
- Development workflows.
- Testing strategy.
- Security controls.
- Technical debt.
- Operational constraints.
- Missing information.

The depth of the audit should match the objective and risk of the proposed changes.

## Step 5 — Review the Implementation Plan

Review the proposed improvements before authorizing execution.

A useful implementation plan should include:

- Identified findings.
- Supporting evidence.
- Prioritized recommendations.
- Implementation phases.
- Expected deliverables.
- Acceptance criteria.
- Validation strategy.
- Risks and dependencies.

Reject or refine recommendations that introduce unnecessary complexity or conflict with project requirements.

## Step 6 — Apply Approved Changes

Authorize the appropriate implementation scope.

Changes should be introduced incrementally and remain traceable, reviewable, and verifiable.

The agent should preserve existing functionality unless an intentional modification has been approved.

## Step 7 — Validate the Results

Execute the appropriate project-specific validation procedures.

These may include:

- Unit tests.
- Integration tests.
- End-to-end tests.
- Static analysis.
- Security scans.
- Dependency validation.
- Build verification.
- Documentation checks.
- Performance testing.

Record the actual results and communicate unresolved issues.

## Standard Workflow

Discover → Copy → Audit → Approve → Apply → Validate

## Your First KronForge Audit

For a general repository assessment, begin with the official master prompt:

[Agents-First Documentation Review](https://github.com/Blandskron/KronForge/blob/main/prompts/agents-first-documentation-review.prompt.md)

This asset provides an entry point for preparing repositories for agents-first engineering.

## Next Steps

- [Human Developer Guide](Human-Developer-Guide)
- [AI Agent Guide](AI-Agent-Guide)
- [Enterprise Adoption](Enterprise-Adoption)
- [Core Principles](Core-Principles)
- [Engineering Library](https://github.com/Blandskron/KronForge/tree/main/library)
