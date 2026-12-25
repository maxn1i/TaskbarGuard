# Taskbar Guard

A small Windows tray app that hides the taskbar when you're away, to help protect OLED screens from burn-in.

The taskbar sits in the same place for hours at a time, which makes it a common source of burn-in. Taskbar Guard hides it when you stop using the mouse and keyboard, and brings it back as soon as you return.

## Features

- Hides the taskbar on all monitors after a set idle time (default: 60 seconds)
- Hides the desktop icons along with it, or always, or not at all
- Turns every screen black after a longer idle time (default: 5 minutes)
- Can hold off the black screen while a video is playing
- Global shortcut to hide or show the taskbar (default: Alt+T)
- Optional start with Windows

## Requirements

- Windows 10 or 11 (64-bit)
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) to run the app

## Install

1. Download `TaskbarGuard.exe` from the [latest release](https://github.com/maxn1i/TaskbarGuard/releases/latest).
2. Move it to a permanent folder.
3. Run it. The Taskbar Guard icon appears in the system tray.

## Usage

Click the tray icon (left or right) to hide or show the taskbar, toggle **Start with Windows**, open **Settings** or **About**, or exit.

A manual hide (menu or shortcut) stays until you undo it.

Settings are saved in `%AppData%\TaskbarGuard\settings.json`.

## Build from source

Install the .NET 10 SDK:

```
winget install Microsoft.DotNet.SDK.10
```

Then double-click `build.cmd`. The app is written to `app\TaskbarGuard.exe`.

## Troubleshooting

If the taskbar or desktop icons stay hidden (for example, after ending the app in Task Manager), start Taskbar Guard again, or restart **Windows Explorer** in Task Manager.

## Uninstall

Untick **Start with Windows**, exit the app, then delete the exe and the `%AppData%\TaskbarGuard` folder.

## Disclaimer

Taskbar Guard reduces how long static elements stay on screen. It can't guarantee that burn-in won't happen.

## Author

Made by [maxn1i](https://github.com/maxn1i).

Copyright © 2026 maxn1i. All rights reserved.
