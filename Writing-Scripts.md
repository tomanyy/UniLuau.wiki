# Writing Scripts

UniLuau runs Lua and preprocesses a practical subset of Luau syntax before execution. Supported additions include compound assignment such as `count += 1`, `continue`, type annotations, type aliases, casts, and backtick string interpolation. It is not a complete Luau implementation; unsupported syntax is documented in `Runtime/UniLuau/Luau.cs` in the source repository.

Each Lua Behaviour runs its script in a separate environment. Scripts can access shared built-ins and services, but their own top-level variables are not a global namespace for other scripts. Use `require` for reusable modules.

In the Unity Editor, **Hot Reload** is enabled by default. Saving a changed script while in Play mode restarts that behaviour and cleans up its owned tasks and connections. Inspector values can be edited while playing and read through `script:GetAttribute("Name")`.

```lua
local RunService = game:GetService("RunService")

RunService.Heartbeat:Connect(function(deltaTime)
    print("Frame time: " .. tostring(deltaTime))
end)
```

Disable the behaviour or leave Play mode to stop it. Connections and scheduled work owned by the behaviour are cleaned up when it stops.
