# Modules, Attributes, and Errors

## Modules

Place reusable Lua modules under `Assets/Resources/Lua`. Require them by path relative to that folder, without an extension:

```text
Assets/Resources/Lua/Movement/Helpers.lua
```

```lua
local helpers = require("Movement/Helpers")
helpers.move(script.Parent)
```

Modules are cached while running. Hot reload clears the module cache and reloads the behaviour.

## Inspector attributes

Add attributes manually in the Lua Behaviour **Attributes** list with the **+** control. Set each name, type, and default value; the default is available before the Lua script starts. Supported types are Number, Integer, Boolean, String, Vector2, Vector3, Color, and GameObject. An attribute that is not listed returns `nil`. Read or watch an attribute like this:

```lua
local speed = script:GetAttribute("Speed")
script:GetAttributeChangedSignal("Speed"):Connect(function()
    speed = script:GetAttribute("Speed")
end)
```

## Errors and validation

The inspector checks script syntax and reports missing literal `require` paths. At runtime, errors appear in the Unity Console and on the Lua Behaviour inspector with the script name, source excerpt, and stack frames where available. The Inspector's **Lua Debugger** section also counts runtime errors. The **Status** field shows whether the behaviour is ready, running, disabled, or has an error. See [Performance, Debugging, and Tests](Performance-and-Debugging) for the runtime controls and metrics.
