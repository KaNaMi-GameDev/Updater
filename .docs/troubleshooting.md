# Troubleshooting

[Documentation map](index.md)

## The chain stops after a step

Every step must call `proceed()` or `abort()` after its work completes. For
asynchronous work, call one of these from the operation's completion callback;
returning from the step method does not advance the chain automatically.

## The origin stops processing

Updater disables its origin during construction. Success re-enables all process,
physics, input, and unhandled-input flags. Abort leaves all four disabled. Set
the origin's desired flags explicitly after a failure, especially if some were
disabled before constructing Updater.

## The updater reports invalid setup

Pass a non-null origin and at least one callable. Call `start()` only after
constructing a valid updater. When `wait_process_frames` is enabled, keep the
origin inside the scene tree so it has a `SceneTree` to await.

## The current step name is empty

Step names are created from callable method names after removing the
`_update_step_` prefix. Lambdas or methods with a different name may not produce
the intended display name. An empty name is also returned before a step starts,
after completion, and for out-of-range indices.
