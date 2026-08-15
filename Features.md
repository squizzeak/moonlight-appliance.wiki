# Features

## Controller-aware desktop

- Discovers controllers dynamically through evdev `BTN_MODE` capability.
- Passively reads physical devices without grabbing them, leaving them
  available to Moonlight.
- Supports controller reconnection, changing `/dev/input/eventN` paths, and
  multiple simultaneous controllers.
- Normalizes each stick using its actual evdev axis range and flat value.
- Provides a virtual local mouse only while Moonlight is absent.
- Left stick moves the pointer; right stick scrolls vertically/horizontally.
- A and the right shoulder provide left click.
- short B and the left shoulder provide right click.
- Holding B for one second closes the focused desktop window.

## Safe Moonlight integration

- A short Home/Guide release launches Moonlight or focuses its launcher.
- The action occurs on release, not press, so holding Home to power off a
  controller does not launch Moonlight.
- Home holds of two seconds or longer are ignored locally.
- A disconnect while Home is held is not interpreted as a release.
- Launching Moonlight while KWin Overview is active exits Overview and focuses
  the newly created Moonlight window.
- Synthetic local input stops whenever a Moonlight-class window exists.
- Unknown Moonlight window captions fail conservatively.

## Custom on-screen keyboard

- Complete custom PyQt6/uinput implementation; it is not `wvkbd`.
- QWERTY-style ANSI layout with natural row offsets.
- Esc, F1–F12, Print Screen, Scroll Lock, Pause, navigation keys, arrows,
  punctuation, Menu, Super, and AltGr.
- Sticky Shift, Ctrl, Alt, Super, and AltGr with multiple simultaneous
  modifiers.
- D-pad navigation with hold repeat, A activation, X Backspace, B cancel, and
  L3 sticky-Shift toggle.
- Always-on-top Wayland layer-shell overlay that does not steal focus.
- Occupies and reserves exactly the lower third of the primary screen.
- Recalculates geometry and labels for different resolutions and Plasma scale
  factors.
- Automatically hides when Moonlight appears, no controller is connected, the
  last controller disconnects, or the system sleeps.

## Application switcher

- Holding Y opens KDE's Alt-Tab switcher.
- D-pad navigation selects an application.
- Releasing Y commits the highlighted selection.
- D-pad Down closes the highlighted application and reopens the switcher when
  Y remains held.

## Sleep behavior

- Watches logind's `PrepareForSleep` signal from the main user service.
- Hides the keyboard before sleep.
- Disconnects tracked Bluetooth controllers with `bluetoothctl`; this powered
  off the tested Bluetooth Xbox controller.
- Deliberately avoids USB authorization and dongle power manipulation.
