<p align="center"><img src="images/icon.png" width="96" alt=""></p>

<h1 align="center">Open Canvas Desktop</h1>

<p align="center">Your windows side by side on one wide canvas, for Windows 11.</p>

<p align="center"><a href="https://github.com/wadjbaba-prs/open-canvas-desktop/releases/latest/download/OpenCanvasDesktop-Setup.exe"><b>Download the setup</b></a></p>

![One window in use, with a strip of its neighbours at the left, the right and the bottom](images/canvas.png)

Your windows sit beside, above and below the one you are using, and a strip of each neighbour shows at the edge of the screen. Click the strip and the canvas slides there. No stacking, no squeezing three windows onto one screen.

It moves your real windows and adds almost nothing to the screen. The taskbar, Start and title bars are the ones you know. The idea comes from Open Canvas on OnePlus phones and tablets. This app is not made by OnePlus and has no connection to them.

## Install

1. Download [OpenCanvasDesktop-Setup.exe](https://github.com/wadjbaba-prs/open-canvas-desktop/releases/latest/download/OpenCanvasDesktop-Setup.exe) and run it.
2. The file is not signed, so Windows may show **Windows protected your PC**. Choose **More info**, then **Run anyway**. To check your download first, compare its SHA-256 with the one on the [release page](https://github.com/wadjbaba-prs/open-canvas-desktop/releases/latest).
3. Choose **Install**. It installs for your account only and needs no administrator.

To update, run a newer setup. Your settings stay. To remove it: Windows Settings, **Apps**, **Installed apps**, **Open Canvas Desktop**, **Uninstall**.

It is made for 64-bit Windows 11 and has been tested there. It should also run on Windows 10 version 1903 or later with .NET Framework 4.8, but nobody has tried that yet.

## First steps

Start **Open Canvas Desktop** from Start. Its icon appears in the notification area. `Win+Shift+O`, or a right-click on the icon, turns the canvas on and off. Turning it off puts every window back where it was.

| To | Do this |
|---|---|
| Go to a neighbour | Click its strip at the edge, or press `Win+arrow` |
| Look at a neighbour without going there | Rest the pointer on its strip |
| See the whole canvas | `Win+Tab`, or click the icon |
| Move a window | Drag its title bar, or press `Win+Shift+arrow` |
| Split the view | Pull the line beside a neighbour towards the middle, or press `Win+Z` |
| Full screen | Maximise a window that has the view to itself, or press `Win+Shift+Enter` |
| Keep a window in view | Drag it to the side of the screen, or press `Win+Shift+P` |
| Float a window | Drag it to the target at the top, or press `Win+F` |
| Take a file to a neighbour | Drag it onto the edge and hold it there |

With a precision touchpad, slide three fingers to move along the canvas and pinch four fingers for the overview.

![The overview: all windows in their rows](images/overview.png)

## What else it does

- **Remembers your arrangement** when the canvas goes off and on, and after a restart.
- **Groups**: save a set of windows with their places, and open them all again with `Win+Ctrl` and a number.
- **Rules per app**: which apps join the canvas, and whether they open floating, in full screen, at a set width or next to a particular app.
- **Shows who needs you**: the side where a window asks for attention lights up softly.
- **Your own shortcuts and gestures**, in the settings.
- **Your wallpaper behind it all**: choose how soft it looks, and how much white or black lies over it.

![A window pinned to the right, while the rest of the canvas slides past](images/pinned.png)

![The settings](images/settings.png)

## Good to know

- While the canvas is on, it replaces Snap, Task View, `Alt+Tab` and the three- and four-finger swipes of Windows. When it goes off, you have them back.
- It works on the main screen. Windows on other monitors are left alone, and so are windows that run as administrator.
- It does not connect to the internet. Settings and the remembered arrangement stay on your computer.
- If the app is ever killed, a small second process puts Windows' own settings back.

## Something wrong?

Open an [issue](https://github.com/wadjbaba-prs/open-canvas-desktop/issues) and say what you did and what happened. The log helps: `%LOCALAPPDATA%\OpenCanvasDesktop\log.txt`. It can contain names of apps and folders, so have a look before you share it.

This repository holds the download. The source code is not published.
