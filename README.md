# ConditionInsightForge

**Reusable analytics components for industrial asset condition, reliability, and maintenance evidence.**

ConditionInsightForge is a proposed shared capability for analyzing industrial sensor signals and deriving reusable asset-health insight. Its intended areas include sensor feature extraction, condition baselines, anomaly and fault patterns, degradation signals, and remaining-useful-life estimates.

**Portfolio status: DEFER as a standalone product; PACKAGE/EXTEND by default.** The current plan treats this as a shared analytics capability that should live with an accountable existing owner and be consumed by asset-specific products. This repository documents the proposed boundary and package-entry criteria; it does not authorize a separate deployed service.

## Capability concept

The proposed reusable capability may support consumers with:
- **Sensor features:** derive reusable signal features from authorized, consumer-provided telemetry.
- **Condition baselines:** compare observations with suitable asset- or operating-context baselines.
- **Anomaly and fault patterns:** surface patterns for downstream review without asserting a confirmed fault.
- **Degradation signals:** examine changes in condition over time.
- **Remaining useful life:** support exploratory estimates under explicit assumptions and uncertainty.
- **Reusable contracts:** provide consistent inputs, outputs, provenance, compatibility, and conformance expectations across consuming products.

These are proposed capability areas, not claims that algorithms, packages, models, or industrial integrations are implemented.

## Ownership boundary

Consumers retain ownership of telemetry ingestion, asset identity, asset-specific taxonomies, operating context, alert policy, maintenance workflows, and final operational decisions. This capability should not become a second telemetry platform or an end-to-end monitoring service.

A predicted anomaly is not a confirmed failure; a remaining-useful-life estimate is not a guarantee. Maintenance and safety decisions remain with qualified operators and asset owners.

## Package-first disposition

The current portfolio decision is to defer a standalone repository or service and prefer packaging or extending the existing owner. Before a package is approved, it needs an accountable maintainer, at least two confirmed consumers, a stable versioned contract, dependency/runtime/compatibility policy, conformance tests, and evidence that a package is the smallest suitable distribution form.

## Current status

This repository documents the capability concept and its discovery context. It does not claim that industrial telemetry processing, fault detection, degradation analysis, remaining-useful-life estimation, or production maintenance workflows are implemented or validated.

No architecture, data model, sensor standard, signal-processing method, algorithm, model provider, package boundary, runtime, or release strategy is selected.

**ConditionInsightForge is a provisional planning name. It has not been legally cleared.**

## Documentation

- [Documentation index](docs/README.md)
- [Capability overview](docs/product-overview.md)
- [Capability scope](docs/product-scope.md)
- [Competitive landscape](docs/competitive-landscape.md)
- [Naming and brand research](docs/naming-and-brand.md)
- [Discovery and package validation](docs/discovery-and-validation.md)

## Product description

Reusable industrial asset-health analytics for sensor feature extraction, condition baselines, anomaly and fault patterns, degradation signals, and remaining-useful-life estimates.

## Repository operation and contributor guidance

This repository also contains a portable engineering baseline for contributors and automated agents. The guidance in this section describes how to collaborate safely in this repository; it is not part of the ConditionInsightForge product definition or an implementation decision.

### Agent Skills and recovery

- The public Agent Skills catalog is at [.agents/skills/README.md](.agents/skills/README.md). Load a Skill only when its stated task trigger applies.
- Repository-level agent instructions are in [AGENTS.md](AGENTS.md).
- The canonical pending-work and recovery contract is documented in [Pending Work Recovery and Auto-merge Lifecycle](docs/architecture/pending-work-recovery.md). This README points to that contract rather than duplicating its procedure.

### Central Gateway request transport

The central Gateway Issue Inbox does not require a dedicated Gateway tool, MCP server, or connector. An agent can submit and read a request through the authenticated GitHub integration's ordinary Issue operations in the configured Gateway repository. The protected workflow and GitHub App execute the registered operation.

A missing direct connector mutation is a routing signal, not a tooling blocker: first verify the configured instance, target visibility, exact operation, permissions, and compatibility before submitting a request. See [Gateway operation routing](docs/gateway-operation-routing.md) for the full procedure and privacy boundary.

### Adoption overview

This repository was initialized from a reusable GitHub repository template. Its inherited baseline is intended to remain understandable and maintainable through normal reviewed changes.

Use this template when creating a related repository from a template-enabled source. For a Personal account repository, no Organization is required. The standard Gateway path supports both Personal and Organization-owned destinations. The initiating human is identified by a numeric GitHub user ID; actor enrollment and any privileged operation remain subject to the repository's authorization policy.

Template enabled describes the reusable baseline's origin and is not a claim that ConditionInsightForge itself is configured as a template source. Organization Projects v2 (GH-018) is optional and is not required for repository initialization or ordinary GitHub collaboration.

GitHub template creation copies files, not repository administration state. Each destination must independently configure its GitHub App installation, Actions settings, environments, secrets, variables, collaborators, and repository protections as applicable. The local initializer is an emergency/developer fallback; it is not the normal agent execution route.

### Run an adoption preview

For an existing repository that needs to adopt the same portable baseline, first perform a read-only preview against an exact reviewed source revision. Review the proposed paths, ownership, conflicts, destination identity, and permissions before any apply operation.

Applying requires destination Contents:write, Workflows:write, Issues:write, and Pull requests:write. A preview is read-only and does not create a branch, commit, Issue, PR, or change repository settings. Do not treat a successful preview as evidence that an apply or merge occurred.

### Propose a shared baseline update

Shared baseline updates use a separate Preview and Apply lifecycle through the configured Gateway. The consumer does not dispatch a target-local privileged workflow or create the update commit directly.

A preview request uses the `bootstrap.adoption` operation and the `template_update_preview` sub-operation. Its result binds the exact destination base SHA and a deterministic plan digest. An Apply request uses `template_update_apply`, a fresh request ID, the same source revision, and the Preview-bound destination state.

The request contract includes these fields:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_preview",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW"
  }
}
```

The Apply request uses `"operation": "template_update_apply"` and must carry the exact `destination_base_sha` and `plan_digest` from its Preview. Its `idempotency_key` is the exact deterministic value returned by Preview, not a substituted value:

```json
{
  "operation": "bootstrap.adoption",
  "params": {
    "operation": "template_update_apply",
    "destination_base_sha": "EXACT_40_CHARACTER_SHA_FROM_PREVIEW",
    "plan_digest": "EXACT_SHA256_FROM_PREVIEW",
    "idempotency_key": "EXACT_IDEMPOTENCY_KEY_FROM_PREVIEW",
    "existing_pr": {
      "pull_request_number": 0,
      "tracking_issue_number": 0,
      "head_branch": "EXACT_BRANCH",
      "head_sha": "EXACT_40_CHARACTER_SHA"
    }
  }
}
```

For new changes, the Apply permission set includes Contents:write, Workflows:write, Issues:write, and Pull requests:write. Existing-PR updates use the narrower contract documented by the routing Skill. The updater preserves repository-owned files, stops on digest conflicts, rechecks the exact destination base, and verifies the resulting PR head and file contents. It does not merge or enable per-PR Auto-merge.

## Development and validation

Product implementation and technical choices remain open. When a future change modifies repository policy or automation, follow [AGENTS.md](AGENTS.md), the relevant Skill, and the owning contract before editing.

The inherited repository policy workflow runs its applicable checks on pull requests. A skipped, queued, or missing check is not a passing result. Verify the exact pull-request head and its aggregate `PR gate` before merging.
