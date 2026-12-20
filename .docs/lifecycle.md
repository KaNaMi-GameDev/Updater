# Lifecycle

[Documentation map](index.md) | [Next: Troubleshooting](troubleshooting.md)

## Step transitions

`start()` sets the current index to `-1` and calls `proceed()`, which moves to
step 0. Updater invokes a step and waits for that step to call `proceed()` or
`abort()`. A synchronous step can continue immediately; an asynchronous step
should continue from its completion callback. If it does neither, the chain
stays active at that step.

After the final step calls `proceed()`, the index equals the number of steps.
Updater then emits `updated(true)`. The `proceeded` signal also emits for this
final call before completion. Neither signal includes the step index; query
`get_current_update_index()` or `get_current_update_step_name()` if needed.

When `wait_process_frames` is true, each `proceed()` waits for one process frame
before it runs the next step or completes. The origin must be inside a
`SceneTree` for this option.

## Origin processing

Construction disables all four processing flags on the origin: process,
physics process, input, and unhandled input. This also happens before `start()`.
Successful completion sets all four flags to true, even if some were disabled
before construction.

`abort()` emits `updated(false)` and ends the update, but does not restore the
origin's processing flags. If the origin should resume, restore the desired
flags explicitly after the failure. `enable_process(true)` enables all four
flags together.

## Signals and results

Connect to `updated` before `start()` to observe the result. It emits true only
after the last step completes. An abort with an empty error string suppresses
`push_error()` but still emits false. Calling `abort()` when idle only produces
a warning when warning output is enabled and does not emit `updated`.

`proceeded` emits once for each `proceed()` call, before an optional frame wait
and before the next step is invoked. It has no arguments and does not indicate
success or failure.
