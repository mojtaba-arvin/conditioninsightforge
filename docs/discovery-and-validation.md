# Discovery and package validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ConditionInsightForge shared analytics capability. It is not an approved package contract, architecture, safety standard, or release gate.

## Ownership and consumers

- Which existing repository or organization should own and maintain the shared capability?
- Who is accountable for releases, security updates, compatibility, and support?
- Which two or more concrete products will consume the capability?
- Have those consumer maintainers explicitly confirmed the need and the intended boundary?
- Which analytics are truly shared, and which belong in asset-specific products?

## Sensor and asset context

- Which sensor families, units, sample rates, and data formats matter to confirmed consumers?
- Which preprocessing and data-quality checks are required?
- What asset identity and operating context must each consumer provide?
- How should changes in load, environment, duty cycle, and operating mode affect interpretation?
- What data-quality conditions should cause a result to be withheld?

## Baselines, anomalies, and fault patterns

- Which baseline definitions are meaningful for each asset category?
- How are startup, shutdown, maintenance, and operating-regime changes represented?
- What qualifies as an anomaly for a particular consumer?
- Which fault taxonomies already exist and must remain consumer-owned?
- What reference data and expert review are available for validating patterns?

## Degradation and remaining useful life

- Which degradation outcomes are meaningful and observable?
- What failure and maintenance histories are available under appropriate rights?
- What is the intended definition of remaining useful life for each consumer?
- How should uncertainty, censoring, changing maintenance practices, and asset heterogeneity be handled?
- What evidence is needed before an estimate may be used for planning?

## Package governance

- Which programming languages and runtimes are actually needed?
- What stable input/output contract is common across confirmed consumers?
- Which dependencies, compatibility guarantees, and deprecation policy are required?
- Which conformance fixtures and consumer acceptance tests will validate behavior?
- What versioning and release process can the accountable maintainer support?
- Is a package truly the smallest suitable distribution form, or is extension of an existing owner preferable?

## Safety, privacy, and operational authority

- Which telemetry and asset records are sensitive or commercially restricted?
- What rights and permissions apply to each source?
- How are consumer and tenant boundaries protected?
- What retention, deletion, audit, and access controls are required?
- Which outputs could influence safety-critical maintenance decisions, and what human review is required?
- How will the capability communicate out-of-scope conditions and uncertainty?

## Proposed validation expectations

The research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. Inputs must identify the relevant sensor and operating context and be authorized for the consumer's intended use.
2. Derived features and analytics must be traceable to input coverage, feature definitions, baseline versions, and method versions.
3. Missing, malformed, stale, unauthorized, or out-of-scope inputs must be surfaced rather than silently converted into confident outputs.
4. Anomaly and fault-pattern outputs must be distinguished from confirmed faults.
5. Remaining-useful-life outputs must expose assumptions and uncertainty and must not be presented as guarantees.
6. Conformance fixtures must cover representative sensor conditions, asset contexts, data-quality failures, and version compatibility.
7. Consumer control over telemetry, taxonomy, alert policy, and maintenance decisions must remain explicit.

## Evidence required before claims are made

Do not claim anomaly-detection accuracy, fault diagnosis, degradation prediction, remaining-useful-life accuracy, reduced downtime, prevented failure, equipment safety, or production readiness without evidence appropriate to each asset category, operating context, and evaluation design.

Useful evidence may eventually include authorized representative telemetry, documented asset context, expert-reviewed fault examples, maintenance and failure histories, out-of-distribution cases, sensor-quality failures, reproducibility checks, conformance fixtures, and feedback from confirmed consumer teams. The exact evidence set, sample scope, and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or package implementation decision is established by this document. It does not choose sensor protocols, feature algorithms, baseline methods, fault taxonomies, remaining-life models, programming languages, runtimes, package registries, schemas, APIs, databases, deployment topology, or release processes.

Those decisions should follow confirmed consumers, an accountable owner, source permissions, package-entry criteria, and measurable conformance evidence rather than being inferred from this discovery note.
