# JARVIS

JARVIS is an open-source project designing persistent personal intelligence infrastructure. Its goal is to support work across sessions, devices, and model providers while keeping people in control of their data and consequential actions.

## The engineering problem

A workflow that depends on one provider, one device, or a chain of tightly coupled integrations is difficult to maintain when any dependency changes. Useful long-running assistance also needs to preserve task state, respect authorization, and recover when services fail. JARVIS aims to address these problems through a portable core, explicit component boundaries, versioned interfaces, and replaceable adapters. These design choices are intended to let the system evolve as models, devices, and user needs change.

## Proposed architecture

The portable core would orchestrate persistent tasks, context, model selection, permissions, and integrations. Platform adapters would isolate operating-system behavior. Model adapters would connect local and cloud models, with routing based on task needs, reliability, latency, resource use, privacy, and cost. Windows is the initial reference platform. Cross-platform operation is a longer-term objective.

**JARVIS Center** is the proposed central deployment of the core. It would run independently of a user's primary device and coordinate work across authorized clients. A deployment could start on a single device and move to independent infrastructure as the system matures.

```mermaid
flowchart LR
    Client["Authorized client devices"] --> Center["JARVIS Center"]
    Center --> Core["Portable orchestration core"]
    Core --> State["Task state and context"]
    Core --> Models["Local and cloud model adapters"]
    Core --> Platform["Platform and integration adapters"]
```

The diagram shows proposed components. The security design calls for local-first handling of sensitive data where feasible, explicit control of cloud processing, least privilege, and human oversight of consequential actions.

## Release status

This first release contains architecture and engineering documentation and sample configuration files. It contains no distributable application runtime. The portable core, model orchestration, persistent state, and JARVIS Center are planned infrastructure. The roadmap describes the intended order of validation and identifies longer-term implementation and research directions.

## Documentation and contributions

- [Vision](docs/VISION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Public roadmap](docs/ROADMAP.md)
- [Engineering principles](docs/ENGINEERING_PRINCIPLES.md)
- [Benchmark methodology](docs/BENCHMARK_METHODOLOGY.md)
- [Contributing](CONTRIBUTING.md)
- [Security and disclosure](SECURITY.md)

Architecture and documentation reviews, benchmark designs, and reproducible experiments are useful contributions at this stage. Future academic collaboration could investigate distributed orchestration, human oversight in automation, or the conditions under which independent model review improves engineering outcomes.

## License

This repository is released under the [Apache License 2.0](LICENSE).
