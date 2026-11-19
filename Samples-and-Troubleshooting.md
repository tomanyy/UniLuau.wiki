# Samples and Troubleshooting

## Import samples

After installing UniLuau, open its entry in Package Manager and expand **Samples**. Import **Lua examples and smoke tests** to copy scripts into your project. `EverythingTest.lua` is a broad Play Mode smoke test; it expects `SampleScene` to contain `Main Camera`, `Cube`, and `Capsule`. Audio and Animator checks are skipped unless you add Boolean attributes `AllowAudioTest` and `AllowAnimationTest` with default value `true`; the audio check also needs `Assets/Resources/Audio/LuaTestClip` and the Animator needs a `LuaTestFloat` parameter. Scene loading is deliberately not performed by the test.

Other examples include a first-person controller and separate audio, animation, and scene-loading scripts. Check each script's setup notes before running it.

## Run automated tests

The package's scheduler lifecycle tests are in `Tests/Editor`; run them from Unity's Test Runner in EditMode. GitHub Actions runs this suite from `Tests/UnityProject` and builds Linux and Windows players. Configure a repository secret named `UNITY_LICENSE` for GameCI. `UNITY_EMAIL` and `UNITY_PASSWORD` are optional account-license variables.

## Troubleshooting

**The behaviour says “Missing script.”** Assign a `.lua` or `.luau` TextAsset in the Inspector.

**A component or property cannot be found.** Confirm the GameObject has that Unity component and use the component's actual Unity type name. Inspector labels such as `Field of View` may need bracket notation: `camera.Projection["Field of View"]`.

**A module cannot be found.** Put it under `Assets/Resources/Lua`, check path capitalization, and omit the `.lua` extension in `require`.

**Audio cannot find a clip.** Put it under `Assets/Resources` and pass its path relative to `Resources`, without an extension. The smoke test expects `Audio/LuaTestClip`.

**Scene loading fails.** Ensure the scene is included in Build Settings / Build Profiles.

**The Unity test command says the Editor version is not installed.** Install the Unity version listed in `Tests/UnityProject/ProjectSettings/ProjectVersion.txt`, or change that test host version to one installed locally. The package itself requires Unity 6.

**GitHub rejects a push that adds `.github/workflows/`.** The classic Personal Access Token used for HTTPS needs both `repo` and `workflow` scopes. SSH authentication is another option if an SSH key is registered with GitHub.

**The editor reports a GUID conflict after installing the package.** The package and project contain duplicate copies of the same assets. Remove the old copies from `Assets/Editor` and `Assets/Plugins/MoonSharp`, plus old UniLuau scripts under `Assets/Scripts`, then let Unity reimport. Keep a backup or commit before deleting project assets.

**A vector attribute is clipped.** Let Unity finish recompiling the Inspector drawer, then reselect the Lua Behaviour to redraw the attribute list.
