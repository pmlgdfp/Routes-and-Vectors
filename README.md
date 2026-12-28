# Routes and Vectors

Route with times, vectors and directs on the map.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest) · [Manual in PDF](manual/Routes-and-Vectors-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=downloads)

![Routes and Vectors](images/route.png)

## Install and use, in short

1. Download [`Routes-and-Vectors-Quick.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Click the aircraft type (for example `A320`) in the label.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Routes and Vectors** draws the route of the flight with the time at each point, and lets you give headings and directs with the mouse.

### What it is for

- See at what time the flight passes each point.
- Give a heading or a direct without typing.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Routes-and-Vectors-Quick.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Routes-and-Vectors-Setup.exe`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Routes-and-Vectors.zip`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Routes-and-Vectors.dll`](https://github.com/pmlgdfp/Routes-and-Vectors/releases/latest/download/Routes-and-Vectors.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Routes-and-Vectors-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Routes and Vectors** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Routes-and-Vectors-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Routes-and-Vectors-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Routes-and-Vectors.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Routes-and-Vectors.dll**.
3. Click **Routes and Vectors** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Routes-and-Vectors-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Routes-and-Vectors-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Routes and Vectors**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The route with the times

![The route with the times](images/route-numbered.png)

| No. | What it is |
|---|---|
| **1** | Click the aircraft type to show the route. |
| **2** | Estimated time (UTC) at each point, in green. |

### A vector being given

![A vector being given](images/vector-numbered.png)

| No. | What it is |
|---|---|
| **1** | Position ball of the aircraft: press and pull. |
| **2** | Heading and distance to the mouse. |
| **3** | Dashed, the point of the route it will join. |

## Step by step

### Showing the route

1. Click the aircraft type (for example `A320`) in the label.
2. Click again to remove it.

### Giving a heading

1. Press the position ball of the aircraft, pull and release where you want.
2. Tell the heading to the pilot. The route now counts with it.
3. <kbd>Esc</kbd> or the right button cancels.

### Giving a direct

1. Pull to the point of the route. Its name appears.
2. Release on the point. With <kbd>Alt</kbd> pressed it always gives a heading.

> [!NOTE]
> Vectors only work on the flights that you have assumed. With a given heading, the label shows a small square in place of the next point (project **Radar-Labels**).

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Routes-and-Vectors/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Routes-and-Vectors
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
