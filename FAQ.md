---

[[简体中文|常见问题]]

---

- [Will there be a Windows/Linux/iOS version?](#will-there-be-a-windowslinuxios-version)
- [Why is the seeking time not precise when pressing arrow keys?](#why-is-the-seeking-time-not-precise-when-pressing-arrow-keys)
- [Is there a frame step function?](#is-there-a-frame-step-function)
- [How to adjust speed?](#how-to-adjust-speed)
- [How to collect log files when reporting an issue?](#how-to-collect-log-files-when-reporting-an-issue)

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

## How to collect log files when reporting an issue?

When reporting an IINA problem the issue template has a section for including log files. Log files are important evidence for identifying the cause of a problem. By default logging is disabled. Collecting log files involves enabling logging, reproducing the problem, dropping the generated log files into the issue template and disabling logging.

To enable logging follow these instructions:
- Start IINA
- Click on  `Settings…` under the `IINA` menu
- The settings panel appears
- On the left side of the panel click on `Advanced`
- Slide the `Enable advanced settings` toggle button to be on (blue)
- Click on the checkbox `Enable logging to file` 
- Confirm the settings panel looks like the screenshot below
- **Restart IINA** to activate logging

![enable-logging](https://github.com/user-attachments/assets/2e7423e3-8b3b-438e-9bc3-42f7b4f74375)

Once IINA has restarted, reproduce the problem. Then:
- Click on  `Settings…` under the `IINA` menu
- The settings panel appears
- On the left side of the panel click on `Advanced`
- Click on `Open log directory`
- A new `Finder` window appears containing the logs for this session
- **Quit IINA** to complete the log files

The `Finder` window contains two files, `iina.log` and `mpv.log`. To attach the log files to this issue, drag-n-drop them from the `Finder` window to the `Logs` section of the issue being created. Include both the `iina.log` and the `mpv.log` files.

**DO NOT FORGET** to disable logging once you have obtained log files for the problem. IINA does not restrict the size of log files or delete old logs. If you leave logging enabled the logs will continue to accumulate.

---

The log files can also be accessed using [Terminal](https://support.apple.com/guide/terminal/welcome/mac). They can be found under the directory `~/Library/Logs/com.colliderli.iina`. With logging enabled IINA creates a new log directory each time it is started. If accessing the logs using `Terminal` be sure to obtain them from the latest log directory:
```bash
low-batt@gag ~$ cd ~/Library/Logs/com.colliderli.iina
low-batt@gag com.colliderli.iina$ ls -la
total 0
drwxr-xr-x   4 low-batt  staff  128 Oct 11 16:14 .
drwxr-xr-x@ 21 low-batt  staff  672 Mar 30  2023 ..
drwxr-xr-x@  4 low-batt  staff  128 Oct 11 16:14 2024-10-11-16-14-28_4MlDna
drwxr-xr-x@  4 low-batt  staff  128 Oct 11 16:14 2024-10-11-16-14-47_VQOLs4
low-batt@gag com.colliderli.iina$ cd 2024-10-11-16-14-47_VQOLs4
low-batt@gag 2024-10-11-16-14-47_VQOLs4$ ls
iina.log	mpv.log
low-batt@gag 2024-10-11-16-14-47_VQOLs4$ 
```