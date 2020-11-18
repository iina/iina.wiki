---

[[简体中文|常见问题]]

---

- [Will there be a Windows/Linux/iOS version?](#will-there-be-a-windowslinuxios-version)
- [Why is the seeking time not precise when pressing arrow keys?](#why-is-the-seeking-time-not-precise-when-pressing-arrow-keys)
- [Is there a frame step function?](#is-there-a-frame-step-function)
- [How to adjust speed?](#how-to-adjust-speed)

---

## Will there be a Windows/Linux/iOS version?

No. See [#674](https://github.com/iina/iina/issues/674), [#714](https://github.com/iina/iina/issues/714) and [#900](https://github.com/iina/iina/issues/900).

## Why is the seeking time not precise when pressing arrow keys?

IINA uses keyframe seek by default.

To use exact seek, please duplicate the default key binding scheme and change the action for the left/right key to something like

```
seek 5 relative+exact
```

as shown in the screenshot below.

![Use exact seek](https://i.imgur.com/BIc9txp.jpg)

Please note that exact seek can be slow when playing large files.

## Is there a frame step function?

Yes, it's <kbd>Option</kbd>+<kbd>Arrow keys</kbd> in the default key binding scheme.

Tip: Alternative menu items will be revealed for opened menus while holding the <kbd>Option</kbd> key.

## How to adjust speed?

<kbd>Command</kbd> + <kbd>Option</kbd> + <kbd>[</kbd> or <kbd>]</kbd>
