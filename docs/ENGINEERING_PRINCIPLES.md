# Engineering principles

## Decisions and evidence

State the problem, assumptions, alternatives, and success criteria before making a consequential technical choice. Prefer measured results from representative workloads. Record the environment, procedures, and limitations so another person can reproduce the comparison. Use independent review for high-impact decisions and check whether it identifies verified problems or improves results.

## Modularity, portability, and maintainability

Give each component a defined responsibility and keep platform-specific and provider-specific behavior behind adapters. Use versioned, testable contracts so components can be replaced without having to redesign the core. Treat compatibility and migration effort as part of the cost of a change. Track technical debt with its operational impact and revisit it as evidence changes. Adopt technologies based on sustained maintenance, resource needs, portability, and migration cost as well as immediate capability.

## Incremental Secure by Design

Establish trust boundaries early and validate them as capabilities become available. Grant least privilege and make authorization explicit for each action and data flow. Retain the minimum data a task requires, favor local processing for sensitive information where feasible, and keep cloud processing subject to policy and authorization. Require human oversight for consequential actions. Plan audit records, threat modeling, and security validation alongside capability design.

## Operational reliability

Make task lifecycle and failure states explicit. Design bounded retries, cancellation, interruption, recovery, and graceful degradation before depending on autonomous operation. Verify behavior during unavailable services and partial failures. Use observable state transitions and reproducible tests to diagnose variation. Keep telemetry limited to data necessary for diagnosis and accountability.

See the [architecture](ARCHITECTURE.md) and [benchmark methodology](BENCHMARK_METHODOLOGY.md).
