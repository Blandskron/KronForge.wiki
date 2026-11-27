# Human Developer Guide

## Introduction

KronForge helps software developers and engineering professionals adopt structured, reusable, and verifiable engineering practices.

It can be used independently or alongside AI assistants and coding agents.

The objective is to improve engineering capabilities without compromising professional judgment, accountability, or software quality.

## The Developer's Role

Developers remain responsible for understanding the system, evaluating technical decisions, and ensuring that implementations satisfy project requirements.

AI assistance does not remove engineering responsibility.

Developers should:

- Understand business and technical requirements.
- Define implementation objectives.
- Evaluate architectural decisions.
- Review generated code.
- Validate security and privacy considerations.
- Verify test results.
- Maintain documentation.
- Communicate technical risks.

## Development Lifecycle

KronForge can support every stage of the software development lifecycle.

| Stage | Engineering Focus |
|---|---|
| Discovery | Understanding problems and requirements |
| Planning | Scope, specifications and acceptance criteria |
| Architecture | System design and technical decisions |
| Development | Implementation and code quality |
| Testing | Functional and non-functional validation |
| Security | Threat modeling and vulnerability management |
| Delivery | CI/CD, deployment and release management |
| Operations | Observability, reliability and incident response |
| Evolution | Refactoring, modernization and technical debt |

## Working With AI Agents

When delegating engineering tasks to an AI agent, define:

- The objective.
- The target repository.
- The relevant KronForge asset.
- The authorized scope.
- Technical constraints.
- Expected deliverables.
- Acceptance criteria.
- Validation requirements.

Avoid instructions that grant unrestricted authority over critical systems.

## Recommended Task Structure

A well-defined engineering task should contain:

### Objective

Describe the problem and expected outcome.

### Context

Identify relevant architecture, technologies, business requirements, and existing conventions.

### Scope

Define what may and may not be modified.

### Requirements

Describe functional and non-functional expectations.

### Constraints

Identify security, privacy, compatibility, operational, and business restrictions.

### Acceptance Criteria

Define how successful implementation will be evaluated.

### Evidence

Specify the tests, reports, and artifacts required to demonstrate completion.

## Reviewing AI-Generated Code

Generated code should undergo the same engineering scrutiny as manually written code.

Review:

- Functional correctness.
- Architectural consistency.
- Security vulnerabilities.
- Error handling.
- Dependency management.
- Maintainability.
- Performance.
- Test coverage.
- Backward compatibility.
- Documentation.

Do not approve code solely because an AI agent reports successful completion.

## Repository Engineering

A well-maintained repository should provide sufficient context for both humans and agents.

Depending on the project, this may include:

- README.md
- AGENTS.md
- CONTRIBUTING.md
- SECURITY.md
- Architecture documentation.
- Architectural Decision Records.
- Testing instructions.
- Environment configuration examples.
- Deployment documentation.
- Operational runbooks.
- Changelog and release documentation.

Only introduce documentation that provides meaningful value to the project.

## Version Control

Use an appropriate version control strategy based on team size, delivery frequency, operational risk, and project requirements.

Possible strategies include:

- GitHub Flow.
- GitFlow.
- Trunk-Based Development.
- Release branch strategies.

KronForge does not prescribe a universal branching model.

The selected strategy should support traceability, reviewability, collaboration, and controlled delivery.

## Engineering Accountability

Before accepting an implementation, verify that:

- The solution addresses the original objective.
- Changes remain within the approved scope.
- Security and privacy requirements are respected.
- Relevant tests have been executed.
- Documentation reflects actual behavior.
- Known limitations have been communicated.
- Changes can be reviewed and maintained.

## Continuous Learning

Developers should use KronForge to strengthen engineering knowledge rather than merely automate implementation.

Explore unfamiliar concepts, understand recommendations, question assumptions, and evaluate alternative solutions.

AI-generated explanations should be verified against reliable technical references when accuracy is important.

## Related Resources

- [Quick Start](Quick-Start)
- [AI Agent Guide](AI-Agent-Guide)
- [Core Principles](Core-Principles)
- [Learning Guidance](https://github.com/Blandskron/KronForge/blob/main/docs/LEARNING_GUIDANCE.md)
- [Engineering Protocols](https://github.com/Blandskron/KronForge/tree/main/library/domains/engineering-protocols)
- [Software Development](https://github.com/Blandskron/KronForge/tree/main/library/domains/software-development)

---

AI amplifies engineering capabilities. Professional judgment remains essential.
