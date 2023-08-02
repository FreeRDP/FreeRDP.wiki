This page collects migration notes to port your code from FreeRDP 2 to FreeRDP 3.

# Deprecation macros

The following `CMake` options are available to control compiling in deprecated functionality:

* `WITH_FREERDP_DEPRECATED`
* `WITH_FREERDP_DEPRECATED_COMMANDLINE`
* `WITH_WINPR_DEPRECATED`

They default to `OFF` but for compatibility with older software building on `FreeRDP` it might be useful to turn (some) to `ON`

# Deprecated fields 
## In `rdpSettings`

* After #8046 replace your usage of `RdpKeyFile` And `RdpKeyContent` by `PrivateKeyFile` and `PrivateKeyContent`

## In `rdpContext`

## In `rdpRdp`

## In `POINTER_COLOR_UPDATE`

`xPos` has been renamed to `hotSpotX` and `yPos` has been renamed to `hotSpotY`;

# Keyboard Input

`KEYCODE_TYPE_EVDEV` has been renamed to `KEYCODE_TYPE_XKB`, as it previously actually handled `XKB` keycodes, instead of `evdev` keycodes.

If you use `GetVirtualKeyCodeFromKeycode()`  or `GetKeycodeFromVirtualKeyCode()` in your FreeRDP2 code and used `KEYCODE_TYPE_EVDEV` for translation between virtual keycodes and XKB keycodes and wish to do that further, change the used keyboard type from `KEYCODE_TYPE_EVDEV` to `KEYCODE_TYPE_XKB`.

Additionally, FreeRDP3 now supports actual translation between `evdev` keycodes and virtual keycodes. If you want to use that translation, use the keyboard type `KEYCODE_TYPE_EVDEV`.