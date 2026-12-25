# Capability scope

## Product boundary

ConditionInsightForge is a proposed shared analytics capability for reusable industrial asset-health functions. It is not a second telemetry platform, an end-to-end asset-monitoring service, or an autonomous maintenance controller.

No standalone-service, package, or extension decision is established by this document.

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

The capability must not assume permission to collect telemetry or control an asset merely because another product uses its outputs or interface.

## Product-level expectations

Future outputs should:
- identify the relevant input coverage and operating context;
- distinguish raw observations from derived features and inferred patterns;
- make uncertainty and out-of-scope conditions visible;
- be traceable to the relevant feature, baseline, and algorithm versions;
- avoid treating anomalies as confirmed faults; and
- avoid presenting remaining-useful-life estimates as guarantees.

These are expectations to validate, not measured properties or existing implementation guarantees.

## Open ownership and delivery questions

- Who is accountable for the product concept and its long-term maintenance?
- Which user groups and consuming products have a validated need?
- What evidence would confirm distinct value rather than duplication?
- Which delivery form best matches confirmed use cases, dependencies, lifecycle, and support needs?
- What interfaces, compatibility expectations, and change-management practices would intended users require?
- What evidence, if any, would justify a separately distributed component or independently operated service?
- How should ownership boundaries with telemetry sources and asset-specific workflows be maintained?

## Non-goals and boundaries

- **Not a telemetry platform.** Consumers own sensor collection and source-system integration.
- **Not an asset-specific application.** Asset taxonomy and operating context remain with the consumer.
- **Not confirmed fault diagnosis.** An anomaly pattern is evidence for investigation, not proof of equipment failure.
- **Not guaranteed RUL.** Estimated remaining life is uncertain and context-dependent.
- **Not maintenance control.** The capability does not schedule, approve, or execute maintenance.
- **Not safety certification.** No equipment-safety guarantee or regulatory certification is claimed.
- **Not a proven deployed capability.** This documentation does not establish implementation, adopters, conformance, or operational performance.

## Relationship to implementation

This document does not prescribe a signal-processing stack, sensor protocol, data model, algorithm, model provider, package language, runtime, API, database, deployment topology, or release process. Those choices require validated user needs and accountable product ownership.
