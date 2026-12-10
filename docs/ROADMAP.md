# Public roadmap

The current release establishes documented foundations for architecture, engineering principles, and evaluation. The outcomes below are proposed milestones. Their sequence can evolve as work yields evidence.

| Milestone | Intended outcome | Validation objective |
| --- | --- | --- |
| 1. Architectural foundations and technology evaluation | Refine system boundaries and compare candidate choices. Documentation is available in this release. | Make assumptions, trade-offs, evaluation criteria, and reproducibility requirements explicit. |
| 2. Minimal portable core | Demonstrate a small workflow through the core with platform concerns isolated. | Reproduce functional results on the initial Windows reference platform and exercise core behavior without OS-specific adapters. |
| 3. Model integration and controlled orchestration | Run bounded tasks through interchangeable local and cloud model adapters. | Verify model substitution, policy compliance, routing behavior, and controlled fallback with representative tasks. |
| 4. Persistent tasks, context, and memory | Resume work and retrieve relevant context within explicit permissions and retention boundaries. | Verify state consistency after interruption and test cancellation, recovery, access restrictions, and context deletion. |
| 5. Security, reliability, and operational validation | Validate the safeguards and operational behavior that earlier milestones introduce incrementally. | Run threat-model-based checks, failure scenarios, and repeated performance measurements in documented environments. |
| 6. Cross-platform adapters and distributed infrastructure | Extend portability and exercise execution across hosts. | Run comparable workloads across platforms and verify compatibility, authorization, and behavior under connectivity loss. |
| 7. JARVIS Center development | Host persistent orchestration independently and expose controlled access to multiple clients. | Demonstrate task continuity through client disconnects, host recovery, and a deployment migration. |
| 8. Advanced integrations and research directions | Explore home automation, IoT, sensors, robotics, physical systems, and human-machine interaction. | Begin in controlled environments and evaluate authorization, human oversight, failure behavior, and user outcomes before widening scope. |

The [benchmark methodology](BENCHMARK_METHODOLOGY.md) describes how to evaluate comparable alternatives and report uncertainty.
