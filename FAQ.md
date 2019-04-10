---

[[简体中文|常见问题]]

---

- [Will there be a Windows/Linux/iOS version?](#will-there-be-a-windowslinuxios-version)
- [Why the seeking time is not precise when pressing arrow keys?](#why-the-seeking-time-is-not-precise-when-pressing-arrow-keys)
- [Is there a frame step function?](#is-there-a-frame-step-function)
- [How to adjust speed?]()

---

## Will there be a Windows/Linux/iOS version?

No. See [#674](https://github.com/iina/iina/issues/674), [#714](https://github.com/iina/iina/issues/714) and [#900](https://github.com/iina/iina/issues/900).

## Why the seeking time is not precise when pressing arrow keys?

IINA uses keyframe seek by default.

To use exact seek, please duplicate the default key binding scheme and change the action for left/right key to something like

```
seek 5 relative+exact
```

as shown in the screenshot below.

![Use exact seek](https://i.imgur.com/BIc9txp.jpg)

Please note that exact seek can be slow when playing large files.

## Is there a frame step function?

Yes, it's `Option+Cmd+Arrow keys` in the default key binding scheme. Tip: Open menus while holding Option key will reveal more alternative menu items.