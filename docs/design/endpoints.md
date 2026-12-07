# Endpoint storage

**Proposed.** Store a publication once, at the producer. Give each receiving
input its own binding. Two inputs wired to the same output can have different
activity and still read the same value, delta and timestamp.

```mermaid
flowchart TD
    S[Producer output slot] -->|value and notification| A[Active input of node A]
    S -->|value| B[Passive input of node B]
    B -->|read in hook| N[Node B]
    P[Independent probe] -->|wakes| N
```

## Direct scalar

| Stored once per | Fields |
| --- | --- |
| Output | Typed payload slot, optional last-publication time, range of subscribing bindings. For a direct scalar the timestamp also encodes validity. A valid nullable payload can hold null. |
| Input binding | Producer slot, receiving node and activity. Passivation removes this binding as a wake source. |
| Node | Ready flag for this cycle. A clear can set this flag even though the producer has no current publication. |

For a valid direct scalar, `modified` compares its publication time with
the current evaluation time. Its delta is the payload published at that
time. No cycle-end pass has to clear endpoint flags.

| Action in this cycle | Valid | Modified | Last publication | Active consumer |
| --- | --- | --- | --- | --- |
| Publish 7, including a repeated 7 | yes | yes | now | wakes |
| Silence after 7 | yes | no | retained | sleeps unless woken elsewhere |
| Publish null to a nullable output | yes | yes | now | wakes |
| Clear a valid output | no | no | absent | wakes |
| Clear an invalid output | no | no | absent | no wake from this clear |

A write followed by a clear in one hook leaves a ready consumer observing
an invalid endpoint. Reversing the operations leaves a publication. Read
the final state when the consumer runs. [Core endpoint contract, END-1–6][end] ·
[Ordered writes][writes] · [Binding activity][activity]

## Layout and access

Put fixed endpoint metadata in graph-owned arrays. Group payload slots by
concrete type in pre-sized Rust vectors. The plan supplies the typed index
for each direct input. Fan-out adds bindings, with no per-edge payload
copies. Store a hook function pointer per node description. Inside a
generated scalar hook the payload type is known. Generic traversal uses
the endpoint shape's operations to visit children or build a delta.

A view borrows storage for a hook. Use an owned value at a retention point.
In particular, the next collection update may reuse delta storage while
core's recorder still holds the preceding delta. Each tuple written to
the store at stop must preserve what the recorder saw at publication.
[Core eval, CEVAL-4][eval]

## Endpoints with structure

| Shape | Extra state and observable consequence |
| --- | --- |
| Struct, tuple, fixed list | Fixed child slots. Each child has its own validity. A whole read needs `all_valid` of that endpoint. It tests direct required children one level deep. |
| Growing list, dictionary | Track membership separately from child validity and from this cycle's edits. Represent a published empty collection explicitly. Shrinking a list retires the dropped slots and records their removal in the delta. |
| Set | Retain members and the added/removed delta. Membership changes can start or stop a child graph. |
| Reference | Retain the designated endpoint's identity. Repeating a designation is silent. A follower also observes publications of the selected target. |
| Atomic value, signal input | An atomic payload publishes whole. A signal input observes a connection's ticks without reading its payload. |
| Window | Keep arrivals in time order. A count window evicts only at an arrival; a duration window evicts by deadline, whether or not a value arrives. Expose the value that left through `removed_value`. |

### Duration-window expiry

For an arrival at `t` in a window with maximum `Max`, retain the value through
`t + Max` and schedule its exit at `t + Max + smallest_step`. Keep a separate
deadline for every held value. The exit occurs whether or not anything arrives
then; cancel all of a window's outstanding deadlines when its slot is retired.
[TYPE-11][type] · [END-9][end] · [CRUN-3][run]

An exit marks the window modified and wakes active readers as a publication
does. Each value leaves in its own cycle. An exit and an arrival in one cycle
form one tick, with the arrival as its delta and the departing value available
from `removed_value`. An exit-only tick has no delta: a `result` read gives
`value.unset_read`, and a nullable delta read gives null. An exit without an
arrival sets `last_modified` to the exit's time.

A window emptied by exits stays valid but is not all valid. Readiness may fall
when an exit shortens the held arrival span below the minimum. Core's agreed
cases cover the retained boundary, idle exits, coalesced arrival/exit ticks,
missing deltas, readiness and recording/replay. [Window cases][window]

An empty delta is silent on an already valid growing list. Publishing `[]`
truncates it and ticks unless the list is already valid and empty, where the
whole publication is silent. An empty delta establishes a valid empty list
and ticks only for a never-published or wholly invalidated list. If a list still has positions but no valid children, an empty delta
keeps its size, leaves it invalid and does not tick. Publishing `[]` or
writing `size_modified: 0` explicitly truncates that list and ticks. Preserve
the kind of write across the compiler handoff. [TIME-7][time] ·
[END-3 and END-5][end]

Within a graph instance, identify a dynamic child slot by index and generation.
Removing it retires that generation. A later child at the same index
cannot be reached through the old handle. Keep the logical key or index in
a binding that must follow membership changes, and resolve it on rebind.
[Temporal model, TIME-10][time] · [Core endpoints, END-7–10][end]

[end]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/temporal-endpoints.md
[run]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/spec/execution.md
[window]: https://github.com/hhenson/hgl_core/blob/e80aeff785d98121fe26ced988f9bf73bad726cf/tests/conformance/runtime/window_ticks.hgl
[writes]: https://github.com/hhenson/hgl_core/blob/40c3e6ff8391c4cfd2821e9fc5f2cffc3450ab68/tests/conformance/scalar_transitions.hgl
[activity]: https://github.com/hhenson/hgl_core/blob/40c3e6ff8391c4cfd2821e9fc5f2cffc3450ab68/tests/conformance/input_activity.hgl
[eval]: https://github.com/hhenson/hgl_core/blob/40c3e6ff8391c4cfd2821e9fc5f2cffc3450ab68/spec/testing-and-eval.md
[time]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/temporal-model.md
[type]: https://github.com/hhenson/hgl_spec/blob/f94b2a0e044982f41a8c9abe850d30e9ae4825cf/spec/language/types-and-values.md
