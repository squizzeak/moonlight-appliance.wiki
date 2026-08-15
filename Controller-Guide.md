# Controller Guide

Local mappings are active only when Moonlight is absent. When the Moonlight
launcher or an active stream exists, the daemon stops emitting synthetic local
input and leaves the physical controller available to Moonlight.

## Desktop controls

| Control | Action |
| --- | --- |
| Left stick | Move the pointer |
| Right stick | Vertical and horizontal scrolling |
| A | Left click |
| Right shoulder | Left click, including with the keyboard visible |
| Short B release | Right click |
| Hold B for one second | Close the focused window |
| Left shoulder | Right click, including with the keyboard visible |
| D-pad | Arrow keys |
| Select | Show or hide the keyboard |
| Short Home release | Launch Moonlight or focus its launcher |
| Home held for two seconds | No local action |

## Application switching

1. Hold Y for at least 350 ms to open KDE's application switcher.
2. Keep holding Y.
3. Use D-pad Left, Right, or Up to change the highlighted application.
4. Release Y to switch to the highlighted application.

Press D-pad Down while still holding Y to close the highlighted application.
The daemon selects and closes that window, then reopens the switcher if Y is
still held. A quick Y tap has no local action.

## On-screen keyboard

Press Select while Moonlight is absent to show the keyboard.

| Control | Action |
| --- | --- |
| D-pad | Move the key highlight |
| Hold D-pad | Repeat movement through keys |
| A | Type the highlighted key |
| X | Backspace |
| Short B | Hide the keyboard |
| Select | Hide the keyboard |
| L3 / left-stick press | Toggle sticky Shift |
| Right shoulder | Left mouse click |
| Left shoulder | Right mouse click |

Select Shift, Ctrl, Alt, Super, or AltGr on the keyboard to toggle it. Multiple
modifiers can remain selected together, such as Ctrl+Shift. Typing a normal key
uses every active modifier. Hiding the keyboard clears the modifier set.

The keyboard does not take application focus. Its virtual keystrokes are sent
to whichever normal application is focused behind it.
