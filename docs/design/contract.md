# Runtime contract checklist

**Proposed review checklist.** Baseline: Spec `f94b2a0`, Core `e80aeff`.
The linked rules and cases retain their upstream status. Check an item only
when the runtime implements it and its agreed core cases pass. Track proposed
rules and cases separately, never as agreed passes.

| Area | Requirements to check | Contract |
| --- | --- | --- |
| Execution | Run bounds, simulation and real time, `smallest_step`, reverse-order teardown, run store and output. | [CRUN-1–8][run] |
| Graph and runtime composition | Acyclic ranked evaluation, branch-start observations, child captures and lifetime, construction and removal. CTRL-7's runtime mapping-child extension remains proposed. | [TIME-2][time] · [CTRL-2, CTRL-4 and CTRL-7][control] |
| Endpoint kinds | Scalars and nullables, structured collections, sets, atomic values, signals, windows and references: publication, silence, invalidation, delta, validity, modification and timestamps. | [TIME-1–4, TIME-7 and TIME-9–10][time] · [TYPE-11 and TYPE-16][types] · [END-1–11][end] |
| Duration windows | Per-value expiry after the retained boundary, idle ticks, arrival/exit coalescing, missing deltas, `removed_value`, readiness and empty-window validity. | [TYPE-11][types] · [END-9][end] · [Agreed window cases][window] |
| Subscriptions and capabilities | Active/passive bindings, handler selection, scheduler and alarm wakes, clock, logger, global store and run configuration. | [TIME-3, TIME-8–9 and TIME-11–12][time] · [CAP-1–8][cap] |
| Nodes and sources | Node, graph and source execution, lifecycle phases, handler order and admission, yields and dynamic composition. | [Functions and phases][functions] · [Control flow and sources][control] |
| Native provider | Bind every declaration in the pinned core HGL by resolved identity and concrete type. Inventory each declaration with its rule IDs and runtime or rejection cases. | [Native boundaries][native] · [Core HGL][core-hgl] |
| Failures | Error provenance and raising, nullable reads, payload admission, result/nullable failure forms, capture boundaries, cleanup and failed-run output. | [ERR-4–5, ERR-7–8, ERR-12 and ERR-14–15][errors] · [CRUN-6][run] · [CEVAL-6][eval] |
| Test harness | Compile core's ordinary HGL `replay` and `record`; retain independent delta cells; keep conformance packs and the real-time tier separate. | [CONF-1–4 and CEVAL-1–6][eval] · [TST-16][tests] |

## Constraints on the design

- HGL's graph is acyclic. Forwarding does not introduce feedback (TIME-2,
  CTRL-4).
- `replay` and `record` are plain HGL in core, not native harness primitives
  ([execution][run], [core.hgl][replay-record]).
- A recording holds `delta<T>` cells, not the original whole/delta write kind
  or invalidation events. An exit-only duration-window tick has no delta and
  adds no recording entry (TIME-7, TST-16, CEVAL-2–4). Do not use replay as a
  general event-history check.

## Progress report

Generate the declaration inventory and case counts from the pinned sources.
Report runtime and language packs separately, with the real-time tier on its
own line. For each group give passed, failed and not run, and identify the
Spec/Core revisions. Do not carry forward historical totals without rebuilding
the inventory.

[time]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/temporal-model.md
[control]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/control-flow-and-sources.md
[types]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/types-and-values.md
[functions]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/functions-and-phases.md
[native]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/native-boundaries.md
[errors]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/errors-and-diagnostics.md
[tests]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/tests-and-eval.md
[run]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/execution.md
[end]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/temporal-endpoints.md
[cap]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/capabilities.md
[eval]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/testing-and-eval.md
[window]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/tests/conformance/runtime/window_ticks.hgl
[core-hgl]: https://github.com/hhenson/hgl_core/tree/e80aeff785d98121fe26ced988f9bf73bad726cf/hgl
[replay-record]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/hgl/core/core.hgl#L650-L675
