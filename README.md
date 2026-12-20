# Updater

> **Important:** This documentation was created using AI. The module's code
> itself was not created by AI.

A small `RefCounted` coordinator for running named, zero-argument update steps
against a `Node` in **Godot 4.8 or higher**. Each step continues the chain by
calling `proceed()` or stops it with `abort()`.

## Start here

Keep the complete folder at `res://modules/Updater/`. Create the updater after
its origin node is available, connect to `updated`, and then start the chain:

```gdscript
extends Node

var updater: Updater

func _ready() -> void:
	updater = Updater.new(self, [
		_update_step_prepare,
		_update_step_finish,
		])
	updater.updated.connect(_on_updated)
	updater.start()


func _update_step_prepare() -> void:
	updater.proceed()


func _update_step_finish() -> void:
	updater.proceed()


func _on_updated(state: bool) -> void:
	print("Update finished: ", state)
```

The constructor immediately disables the origin's processing. On success,
Updater re-enables it; on abort, processing remains disabled. Read the
[lifecycle guide](.docs/lifecycle.md) before using it for asynchronous work.

## Guides

| Guide | Contents |
| --- | --- |
| [Documentation map](.docs/index.md) | Guide list and reading order |
| [Getting started](.docs/getting-started.md) | Construction and a complete step-chain example |
| [Scripting reference](.docs/scripting.md) | Constructor, methods, signals, and step names |
| [Lifecycle](.docs/lifecycle.md) | Processing, asynchronous steps, completion, and abort behavior |
| [Troubleshooting](.docs/troubleshooting.md) | Stalled chains, invalid setup, and process restoration |
