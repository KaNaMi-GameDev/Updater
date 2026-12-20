# Scripting reference

[Documentation map](index.md) | [Next: Lifecycle](lifecycle.md)

`Updater` extends `RefCounted`. Its constructor takes an origin node, an array
of step callables, and three optional behavior flags:

```gdscript
Updater.new(
	origin: Node,
	update_steps: Array[Callable],
	print_info_enabled: bool = false,
	print_warnings_enabled: bool = true,
	wait_process_frames: bool = false
	)
```

The origin must not be null and `update_steps` must not be empty. Invalid
construction reports an error, and `start()` reports another error if the
instance was not initialized. Callables are invoked without arguments.

## Signals

| Signal | Trigger |
| --- | --- |
| `updated(state: bool)` | Emits `true` after the final step or `false` after `abort()` |
| `proceeded` | Emits at the beginning of every `proceed()` call, including the final completion call |

## Methods

| Method | Behavior |
| --- | --- |
| `start()` | Starts a valid, idle update chain; warns and returns if already running |
| `proceed(message: String = "")` | Advances to the next step or completes after the final step; logs `message` when info output is enabled |
| `abort(error_message: String = default)` | Stops a running chain and emits `updated(false)`; the default includes the origin |
| `proceed_or_abort(state: bool, error_message: String = default)` | Calls `proceed()` for true or `abort()` for false |
| `enable_process(state: bool)` | Sets process, physics-process, input, and unhandled-input flags on the origin |
| `is_updating() -> bool` | Reports whether a chain is currently running |
| `get_update_steps_count() -> int` | Returns the number of configured steps |
| `get_current_update_index() -> int` | Returns the current zero-based index; `-1` before the first step and the count after completion |
| `get_update_step_name(idx: int) -> String` | Returns a configured step's display name, or an empty string for an invalid index |
| `get_current_update_step_name() -> String` | Returns the current step's display name, or an empty string outside a step |

`DEFAULT_UPDATE_STEP_PREFIX` is `"_update_step_"`. Updater removes this
prefix from each callable's method name and capitalizes the remainder for
`get_update_step_name()` and progress messages. `DEFAULT_ERROR_MESSAGE` is
`"Update failed! :: %s"` with the origin substituted.

See [lifecycle](lifecycle.md) for processing and continuation details.
