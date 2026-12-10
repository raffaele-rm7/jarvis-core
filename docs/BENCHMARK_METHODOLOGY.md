# Benchmark methodology

This document proposes a methodology. It contains no completed experimental validation or benchmark results.

## Experimental design

Define the question, baseline, workloads, acceptance criteria, and outcomes before collecting results. Use representative tasks with known expected outcomes or a published grading rubric. Separate correctness and required safeguards from optimization measures. Use synthetic or authorized data and document the inputs, fixture provenance, and license so others can reproduce the comparison.

Record hardware and accelerator details, operating system, driver and tool versions, model identifiers and versions, settings, network conditions, and relevant resource limits. For cloud services, document the observable environment, measurement location, and pricing assumptions. Report opaque details as unavailable. Match inputs, acceptance thresholds, and task constraints across candidates. Hold tunables fixed or vary them explicitly. Separate cold starts from warmed runs, document warm-up and cache state, and control concurrency and background load. Repeat runs, vary or randomize run order where conditions can drift, and report the run count and any exclusions.

## Measurements

| Dimension | Proposed measures |
| --- | --- |
| Functional correctness and AI integration | Task success against ground truth or the rubric, output validity, policy-compliant tool selection, and behavior on invalid inputs or unavailable models. |
| Latency and execution overhead | Startup time, time to first useful output when applicable, end-to-end time, and orchestration overhead relative to a direct baseline. |
| Resource use | CPU and GPU utilization, peak and steady-state RAM and VRAM, and resource use per completed task. Report inaccessible server-side metrics as unavailable. |
| Reliability and recovery | Completion, interruption, and retry rates. Measure recovery time and successful resumption under controlled service failures, timeouts, and restarts. Check for duplicate actions and lost state. |
| Portability and maintainability | Workload pass rate across environments, adapter-specific changes, and effort to replace a component or migrate state using a defined exercise. |
| Security and privacy | Verify expected authorization decisions, test refusal of out-of-scope actions using benign fixtures, and measure which data crosses a boundary or persists. Record safeguards enabled for each run. |
| Cost and efficiency | Report cost per attempt and per successful task, including compute, model usage, retries, and review effort. State the measurement period and pricing assumptions. Measure energy where practical and disclose the measurement method. |

For local versus cloud execution, compare equivalent tasks at the same quality threshold. Separate network and queueing time where observable, include request and transfer costs, and report data handling and resource visibility for each configuration.

## Independent model review

Compare an authoring-only baseline, same-model review, and independent-model review on matched engineering tasks. Use identical input artifacts, references, review criteria, and revision opportunities. Where feasible, include a resource-matched control and limit review budgets. Randomize task order and conceal the review condition from evaluators where possible. Record model versions and settings across repeated runs.

Measure verified defects detected, false positives, defects introduced after revision, agreement with blinded evaluation, review time, and cost. Report effects by task type and severity, including cases with no improvement or a net loss. Account for shared model errors, evaluator disagreement, and the influence of the authoring baseline.

## Reporting and reproducibility

Publish the procedure, environment description, fixture provenance, execution commands where applicable, and sanitized raw observations where rights and privacy allow. Report sample sizes, success and failure counts, and median and tail latency with variability or uncertainty estimates appropriate to the sample. Explain missing observations, exclusions, known biases, and limits on generalization. Keep claims within the measured conditions.
