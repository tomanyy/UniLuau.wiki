# Runtime Status, Tasks, and Tests

## Runtime status and errors

Select a GameObject with a Lua Behaviour to see its runtime status and last error in the Inspector. Script errors are also logged to the Unity Console with the GameObject as context, a source excerpt, and stack frames where available.

The status can be **Not started**, **Missing script**, **Starting**, **Running**, **Error**, or **Disabled**. `LuaBehaviour.RestartScript()` can be called from C# to start the script again.

## Tasks, signals, and cleanup

`task.spawn`, `task.defer`, and `task.delay` return task handles. Cancel them with `task.cancel(handle)` or `handle:Cancel()`, and check `handle.IsCancelled` when needed:

```lua
local handle = task.delay(2, function()
    print("Two seconds elapsed")
end)

task.cancel(handle)
```

When a behaviour is disabled, destroyed, restarted, or hot reloaded, UniLuau cancels its owned tasks, removes signal waiters, disconnects signal handlers, and runs tracked object cleanup. Work from an old run does not resume after teardown.

## Automated tests and CI

EditMode tests are in `Tests/Editor/SchedulerLifecycleTests.cs`. They cover network limits, module dependency invalidation, scheduler ownership, signal connections and waiters, cancellation, and cleanup. GitHub Actions runs the EditMode suite and builds Linux and Windows players with Unity 6. Configure `UNITY_LICENSE` for CI licensing; `UNITY_EMAIL` and `UNITY_PASSWORD` are optional account-license variables. The test host's Editor version is in `Tests/UnityProject/ProjectSettings/ProjectVersion.txt`.
