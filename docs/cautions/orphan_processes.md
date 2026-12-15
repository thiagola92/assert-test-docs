---
icon: lucide/baby
---

# Orphan processes
If a process that has a child processes dies, it children become [orphan processes](https://en.wikipedia.org/wiki/Orphan_process).  

The only way for this to happen is if somebody forcefully `SIGKILL` the **Godot Editor** process and the **test suit** processes during the test execution (terminating only one is fine).  

## Framework review
To better understand when this can happen, let's review how the framework works. First you have your Godot Editor running in front of you:  

```mermaid
graph LR
	godot[Godot Editor Process]
```

And you probably have a **test suit scene** open, like this:  

![](../tutorial/image00.png)

When playing this scene, Godot creates another process to run this scene:  

```mermaid
graph LR
	godot[Godot Editor Process]
	app[Application Process]

	godot --> app
```

Each `AssertScene` will do the same, create another process to run their scene:  

```mermaid
graph LR
	godot[Godot Editor Process]
	app[Application Process]
	test[Test Process]

	godot --> app
	app --> test
```

Now we need to constantly watch the test process for any [stderr](https://en.wikipedia.org/wiki/Standard_streams#Standard_error_(stderr)) message. To avoid blocking the application main thread, we create another thread:  

```mermaid
graph LR
	godot[Godot Editor Process]
	test[Test Process]
	
	subgraph app[Application Process]
		main_thread[Main Thread]
		second_thread[Second Thread]
	end

	godot --> app
	second_thread --> test
```

If you have many `AssertScene`, it will become something like:  

```mermaid
graph LR
	godot[Godot Editor Process]
	test0[Test Process]
	test1[Test Process]
	test2[Test Process]
	
	subgraph app[Application Process]
		main_thread[Main Thread]
		second_thread[Second Thread]
		third_thread[Third Thread]
		fourth_thread[Fourth Thread]
	end

	godot --> app
	second_thread --> test0
	third_thread --> test1
	fourth_thread --> test2
```

## Process termination
Now that we saw that we have a lot of processes, the best way to know where an orphan child can appear is to simulate terminating one of the processes. Let's assume this state:  

```mermaid
graph LR
	godot[Godot Editor Process]
	test["Test Process"]
	
	subgraph app[Application Process]
		main_thread[Main Thread]
		second_thread[Second Thread]
	end

	godot --> app
	second_thread --> test
```

### Test process
> Terminating test process is fine.  

It would terminate itself using `get_tree().quit()`, so it was already expected to be forcefully terminated.  

```mermaid
graph LR
	godot[Godot Editor Process]
	
	subgraph app[Application Process]
		main_thread[Main Thread]
		second_thread[Second Thread]
	end

	godot --> app
```

!!!warning
	The only chance of it creating an orphean process is if the scene used involves creating more processes. In this case, the user is responsible for terminating them before calling `quit()`.  

### Godot editor process
> Terminating Godot editor process is fine.  

Your test scene should be using an `AssertReport`, which means that it will terminate itself when the tests finish. It becomes a temporary orphan process, but we expect it to disappear alone.  

```mermaid
graph LR
	test["Test Process"]
	
	subgraph app[Application Process]
		main_thread[Main Thread]
		second_thread[Second Thread]
	end

	second_thread --> test
```

!!!note
	Do you ever terminate Godot forcefully while your game is running? You will notice that your game keep running.  

### Application process
> Terminating application editor process is **dangerous**.  

When you terminate the application, all test processes become orphans.  

```mermaid
graph TD
	godot[Godot Editor Process]
	test["Test Process"]
```

Which is not a big problem if they terminate themselves later... But this could not happen. For exaxmple, when the user make a mistake in the code and `get_tree().quit()` never get called:  

```gdscript linenums="1"
func _ready() -> void:
	assert(false)

	# Never called.
	get_tree().quit()
```

Normally, `AssertScene` would terminate processes that run for too long (`AssertScene.timeout`) but this can't happen if application process is dead.  

For this reason we attempt to terminate all children whenever we detects something suspicious:  

- `AssertScene` receives [`tree_exiting`](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-signal-tree-exiting) signal  
- `AssertScene` receives [NOTIFICATION_WM_CLOSE_REQUEST](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-constant-notification-wm-close-request) notification  
- `AssertScene` receives [NOTIFICATION_CRASH](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-constant-notification-crash) notification  
- [`EditorDebuggerSession`](https://docs.godotengine.org/en/stable/classes/class_editordebuggersession.html) emits [`stopped`](https://docs.godotengine.org/en/stable/classes/class_editordebuggersession.html#class-editordebuggersession-signal-stopped)
