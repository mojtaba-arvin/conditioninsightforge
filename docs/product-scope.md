# Capability scope

## Product boundary

ConditionInsightForge is a proposed shared analytics capability for reusable industrial asset-health functions. It is not a second telemetry platform, an end-to-end asset-monitoring service, or an autonomous maintenance controller.

The current portfolio disposition is **DEFER standalone repository; PACKAGE/EXTEND by default**.

## Proposed reusable capability areas

| Area | Intended purpose | Documentation status |
|---|---|---|
| Sensor feature extraction | Derive reusable signal features from consumer-provided telemetry. | Proposed capability; sensors, units, and preprocessing remain open. |
| Condition baselines | Compare observations with relevant reference conditions. | Proposed capability; asset context and baseline methodology remain open. |
| Anomaly patterns | Surface unusual signals for downstream investigation. | Proposed capability; no accuracy or fault-confirmation claim is established. |
| Fault patterns | Represent patterns potentially associated with defined fault modes. | Proposed capability; taxonomy and validation remain open. |
| Degradation signals | Explore changes in condition over time. | Proposed capability; time horizons and evidence remain open. |
| Remaining useful life | Support estimates with explicit assumptions and uncertainty. | Proposed capability; no prediction method or performance target is selected. |
| Provenance | Record inputs, context, feature/baseline versions, and limitations. | Product expectation; exact contract remains open. |

## Consumer-owned responsibilities

Consumers retain responsibility for telemetry ingestion, asset identity, operating context, asset-specific taxonomies, alert thresholds, maintenance scheduling, operational control, and safety decisions.

A shared capability must not infer that it has permission to collect telemetry or control an asset merely because a consuming product can call its package or API.

## Product-level expectations

Future outputs should:
- identify the relevant input coverage and operating context;
- distinguish raw observations from derived features and inferred patterns;
- make uncertainty and out-of-scope conditions visible;
- be traceable to the relevant feature, baseline, and algorithm versions;
- avoid treating anomalies as confirmed faults; and
- avoid presenting remaining-useful-life estimates as guarantees.

These are expectations to validate, not measured properties or existing implementation guarantees.

## Package entry criteria

The shared capability should remain with an accountable existing owner unless all package-entry criteria are met:

1. A named accountable maintainer and canonical repository home are assigned.
2. At least two concrete consumers are identified and explicitly confirmed by the maintainer; planning mappings alone do not count.
3. A stable versioned contract, dependency policy, supported runtimes, compatibility, and deprecation strategy are defined.
4. Consumer-facing acceptance tests and conformance fixtures are available.
5. Evidence shows that a package, SDK, adapter, or contract is the smallest suitable distribution form.
6. A separate service is not proposed without evidence of an independent deployment and versioning lifecycle.

## Non-goals and boundaries

- **Not a telemetry platform.** Consumers own sensor collection and source-system integration.
- **Not an asset-specific application.** Asset taxonomy and operating context remain with the consumer.
- **Not confirmed fault diagnosis.** An anomaly pattern is evidence for investigation, not proof of equipment failure.
- **Not guaranteed RUL.** Estimated remaining life is uncertain and context-dependent.
- **Not maintenance control.** The capability does not schedule, approve, or execute maintenance.
- **Not safety certification.** No equipment-safety guarantee or regulatory certification is claimed.
- **Not a proven deployed package.** This documentation does not establish implementation, adopters, conformance, or operational performance.

## Relationship to implementation

This document does not prescribe a signal-processing stack, sensor protocol, data model, algorithm, model provider, package language, runtime, API, database, deployment topology, or release process. Those choices require confirmed consumers and an accountable package owner.
