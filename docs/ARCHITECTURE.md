# Architecture

This document describes a proposed architecture. The current release provides design documentation. Component interfaces, deployment choices, and implementation technologies remain open.

## System and trust boundaries

The portable core would coordinate work. Platform-specific and service-specific adapters would handle operating-system behavior, model calls, and external integrations. Clients would submit requests and receive status through a defined boundary. External models and services would receive only data permitted for the specific task. User data would be stored separately from public software and configuration examples.

| Proposed responsibility | Boundary and behavior |
| --- | --- |
| Task orchestration | Own durable task state, record transitions, and coordinate scheduling, recovery, cancellation, and interruptions. |
| Model routing | Select permitted local or cloud models using reliability, task complexity, latency, resource use, privacy, and cost. Hand off a limited task scope to any specialized agent. Support independent model review where experiments demonstrate value. |
| Context and memory | Separate transient task inputs from durable context. Retrieve only the context needed for a task and enforce permissions and retention at retrieval and write boundaries. |
| Policy and authorization | Check caller identity, requested capabilities, and data access before dispatch. Require human approval for consequential actions and record policy decisions with minimal sensitive content. |
| Platform and integration adapters | Implement platform or service interactions behind versioned interfaces. Keep credentials and integration-specific concerns at the relevant boundary and return structured outcomes to the core. |
| Operational telemetry | Record state transitions, latency, and failure categories for reproducible testing and diagnosis. Apply data minimization to operational records. |

## Local and remote deployment

An initial reference deployment would run on Windows. The core design should isolate Windows-specific behavior in adapters so cross-platform compatibility can be tested independently. A local deployment could store state and call local models on the same device. Remote execution could use a separate host, with explicit policy and user authorization governing where work runs and which data leaves the device.

JARVIS Center is the proposed persistent host for orchestration, task state, model routing, memory, permissions, and integration coordination. Multiple authorized clients could observe and resume work while remaining independent of the primary notebook. Moving from an initial host to dedicated infrastructure should be possible without changing the core's responsibilities. Hardware independence is a design objective where underlying capabilities allow it.

## Failure handling and continuity

The proposed task lifecycle includes acceptance, queued and active states, waiting for approval or availability, and terminal outcomes. Durable checkpoints would let eligible work resume after interruption. Retries would be limited to operations with known retry semantics. When an external outcome is uncertain, the system would reconcile it or seek review before repeating an action. Cancellation requests would stop eligible work and surface any action that already took effect. Unavailable models, services, or devices would cause work to pause, fall back within policy, or fail with a visible status.

## Interfaces and open decisions

Proposed interfaces cover task submission and status, model invocation, context access, authorization, and integration actions. Their contracts should specify capability discovery, version compatibility, error behavior, and cancellation where applicable. Open decisions include the primary implementation language, persistence and recovery semantics, client transport, identity and authorization design, and the criteria for enabling remote execution. The [engineering principles](ENGINEERING_PRINCIPLES.md) and [benchmark methodology](BENCHMARK_METHODOLOGY.md) guide these choices.
