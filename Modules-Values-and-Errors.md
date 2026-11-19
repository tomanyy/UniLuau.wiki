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

Add attributes manually in the Lua Behaviour **Attributes** list with the **+** control. Set the name, type, and default value; the default is available before the Lua script starts. Supported types are Number, Integer, Boolean, String, Vector2, Vector3, Color, and GameObject. An attribute that is not listed returns `nil`. Read or watch an attribute like this:

```lua
local speed = script:GetAttribute("Speed")
script:GetAttributeChangedSignal("Speed"):Connect(function()
    speed = script:GetAttribute("Speed")
end)
```

## Errors

Runtime errors are reported in the Unity Console with the script name and source location when available.
