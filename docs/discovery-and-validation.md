# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the ConditionInsightForge industrial asset-health analytics concept. It is not an approved product specification, architecture, safety standard, or release gate.

## Ownership, consumers, and delivery form

- Who is accountable for the product concept and its long-term maintenance?
- Which user groups and consuming products have a validated need?
- What evidence would confirm distinct value rather than duplication?
- Which delivery form best matches confirmed use cases, dependencies, lifecycle, and support needs?
- What interfaces, compatibility expectations, and change-management practices would intended users require?
- What evidence, if any, would justify a separately distributed component or independently operated service?
- How should ownership boundaries with telemetry sources and asset-specific workflows be maintained?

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

## Technical and compatibility questions

- Which programming languages and runtimes, if any, are required by validated use cases?
- What input/output expectations are common across intended users?
- Which dependencies, compatibility expectations, and change-management needs should be considered?
- What representative evidence would help compare possible delivery forms?
- What versioning and support expectations do intended users require?
- What information is still missing before any technical or distribution choice can be evaluated?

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

No architecture or implementation decision is established by this document. It does not choose sensor protocols, feature algorithms, baseline methods, fault taxonomies, remaining-life models, programming languages, runtimes, distribution registries, schemas, APIs, databases, deployment topology, or release processes.

Any future decisions should follow validated user needs, accountable ownership, source permissions, and measurable evidence rather than being inferred from this discovery note.
