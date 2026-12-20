# Getting started

[Documentation map](index.md) | [Next: Scripting reference](scripting.md)

## Create an updater

`Updater` is a `RefCounted` class registered with `class_name`. It does not
need a scene, plugin, or autoload. Give it an origin `Node` and a non-empty
`Array[Callable]`. Each callable must refer to a zero-argument method:

```gdscript
extends Node

var updater: Updater

func _ready() -> void:
	updater = Updater.new(self, [
		_update_step_load_data,
		_update_step_apply_data,
		])
	updater.updated.connect(_on_updated)
	updater.start()


func _update_step_load_data() -> void:
	updater.proceed()


func _update_step_apply_data() -> void:
	updater.proceed()


func _on_updated(state: bool) -> void:
	print("Succeeded: ", state)
```

The constructor disables processing on `self` immediately. In this example,
the `_ready()` call continues, but the node's process, physics, input, and
unhandled-input callbacks are disabled until the updater completes.

## Continue after an asynchronous operation

Do not call `proceed()` until the operation for the current step is complete.
Connect its completion signal to `proceed_or_abort()` or call `proceed()` from
the completion callback:

```gdscript
func _update_step_load_data() -> void:
	data_loader.completed.connect(_on_data_loaded, CONNECT_ONE_SHOT)
	data_loader.start()


func _on_data_loaded(state: bool) -> void:
	updater.proceed_or_abort(state)
```

`proceed_or_abort(true)` continues to the next step. Passing `false` aborts the
chain and emits `updated(false)`. See [lifecycle](lifecycle.md) for when to use
`wait_process_frames` and what happens to process state on failure.
