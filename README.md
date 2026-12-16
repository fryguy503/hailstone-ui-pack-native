# Hailstone UI Pack Native

An optional Windows x64 renderer for legacy skins that use the UI Pack
native drawing callbacks. Current versions of
[Hailstone UI Pack](https://github.com/fryguy503/hailstone-ui-pack)
include their own renderer and can run without this plugin.

Install the plugin through Hailstone's Add-ons window if your interface
calls it. The plugin uses the `ui` capability. Servers that
enforce an allowlist need to allow `fryguy503/hailstone-ui-pack-native`.
The Lua renderer handles windows and frames whenever their native path is
unavailable.

Preview 3 supports Hailstone 0.7.3-beta and later builds that use plugin
ABI 4 and Dear ImGui 1.93.0. It keeps version 2 of the Lua drawing protocol
for frame artwork, group health columns and Extended Target replay. Changes
to the font atlas invalidate cached geometry. The SDK's compatibility check
lets the client withhold an incompatible drawing context.

## Build

Use Visual Studio with the x64 C++ build tools. Point the build script at the
client SDK checkout and the same Dear ImGui source as the client. This
release uses Hailstone `a8600167` and Dear ImGui `c1aaac65` built with
`IMGUI_DISABLE_OBSOLETE_FUNCTIONS`.

```powershell
$env:HAILSTONE_SDK_CLIENT = 'C:\src\hailstone-client'
$env:HAILSTONE_IMGUI_SOURCE = 'C:\src\imgui'
.\Build-Native.cmd test
```

The output is `build/ui-pack-native.dll`. The build uses the public
`sdk/hailstone_plugin.h` and the client-pinned Dear ImGui version. The test
loads the DLL in a headless ImGui fixture, checks the SDK handshake, and
exercises drawing, replay and stale texture rejection.
See [Dear ImGui's license](Dear-ImGui-LICENSE.txt).
