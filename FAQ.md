---

[[简体中文|常见问题]]

---

- [Will there be a Windows/Linux/iOS version?](#will-there-be-a-windowslinuxios-version)
- [Why is the seeking time not precise when pressing arrow keys?](#why-is-the-seeking-time-not-precise-when-pressing-arrow-keys)
- [Is there a frame step function?](#is-there-a-frame-step-function)
- [How to adjust speed?](#how-to-adjust-speed)
- [How to collect log files when reporting an issue?](#how-to-collect-log-files-when-reporting-an-issue)
- [How to collect a crash report when reporting an issue?](how-to-collect-a-crash-report-when-reporting-an-issue)
- [How to collect a process sample when reporting an issue?](#how-to-collect-a-process-sample-when-reporting-an-issue)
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

The `Finder` window contains two files, `iina.log` and `mpv.log`. To attach the log files to the issue, drag-n-drop them from the `Finder` window to the `Logs` section of the issue being created. Include both the `iina.log` and the `mpv.log` files.

**DO NOT FORGET** to disable logging once you have obtained log files for the problem. IINA does not restrict the size of log files or delete old logs. If you leave logging enabled the logs will continue to accumulate.

---

The log files can also be accessed using [Terminal](https://support.apple.com/guide/terminal/welcome/mac). They can be found under the directory `~/Library/Logs/com.colliderli.iina`. With logging enabled IINA creates a new log directory each time it is started. If accessing the logs using `Terminal` be sure to obtain them from the latest log directory:
```text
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

## How to collect a crash report when reporting an issue?

If IINA crashes the app will disappear and macOS will display this alert:
![crashed](https://github.com/user-attachments/assets/9740aaff-2bc5-4736-8964-1b772c6a99c6)

When this happens open the macOS [Console](https://support.apple.com/guide/console/reports-cnsl664be99a/mac) application found in `/Applications/Utilities`. Then on the left side of the Console window click on `Crash Reports`. Look for an IINA crash with the date/time the failure occurred:
![console](https://github.com/user-attachments/assets/9298ec7d-0065-436a-839d-9142ffd25874)

Right click on the crash report to bring up the context menu and click on `Reveal in Finder`:
![right-click](https://github.com/user-attachments/assets/334b0448-65ff-4637-9912-bf8465f16066)

In the Finder window right click on the crash report file and click on `Compress`:
![compress](https://github.com/user-attachments/assets/72ada1df-8623-41f1-824d-4ac74418da9f)

This compresses the `ips` file into a `zip` file. This is required to be able to post the file to GitHub:
![zip-file](https://github.com/user-attachments/assets/4bdc1f91-e4c5-4e0b-9ca7-5d12c3fe628f)

If you are creating a new IINA issue on GitHub you can drag-n-drop the `zip` file to the `Crash Report or Process Sample` section of the issue before creating it. If the issue has already been created you can drag-n-drop the `zip` file to the `Add a comment` section and then click on the `Comment` button.

## How to collect a process sample when reporting an issue?

Certain types of coding errors can cause a computer application to stop responding to inputs. This type of failure is referred to as a [hang](https://en.wikipedia.org/wiki/Hang_(computing)). When this happens to an application macOS might display the [spinning beach ball of death](https://en.wikipedia.org/wiki/Spinning_pinwheel) as the cursor when positioned over the app. This type of problem can sometimes be hard to reproduce. A critical piece of evidence for diagnosing a hang is a process sample.

If entering a GitHub issue to report an IINA hang it is desirable to include a process sample. Once IINA is hung, to generate a process sample first start [Terminal](https://support.apple.com/guide/terminal/welcome/mac). Move to your `Documents` directory. Then run this command:

`sample -file sample.txt IINA` 

**NOTE:** This will **overwrite** any existing `sample.txt` file in `Documents`.

The `sample` command may take a while to run. Be patient. Wait for it to finish:
```text
low-batt@gag ~$ cd Documents/
low-batt@gag Documents$ sample -file sample.txt IINA
Sampling process 14321 for 10 seconds with 1 millisecond of run time between samples
Sampling completed, processing symbols...
Sample analysis of process 14321 written to file sample.txt
low-batt@gag Documents$ 
```

To attach the process sample to the issue, open a `Finder` window, navigate to your `Documents` folder then drag-n-drop the `sample.txt` file to the GitHub issue you are creating.

---

It is also possible to use the [Activity Monitor](https://support.apple.com/guide/activity-monitor/welcome/mac) to collect a process sample . To do that instead of using `Terminal`, follow these instructions:
- Open `Activity Monitor` in `/Applications/Utilities`. 
- Find IINA in the list of processes displayed by the monitor
- Click on IINA in the `Process Name` column to select that process
- Then click on `Sample Process` under the `View` menu
- A panel will appear titled `Sample of IINA`
- Wait for the `Activity Monitor` to finish sampling IINA
- When `Activity Monitor` finishes click on the `Save…` button and save the report to a file