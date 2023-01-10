## General Help

[Adding a New Game Controller Mapping under AntiMicroX](./Adding-A-New-Game-Controller-Mapping-under-AntiMicroX)  
[Mouse Settings](./Mouse-Settings)  
[Automatically Loading Profiles](./Automatically-Loading-Profiles)

## Button Assignment Help

[Advanced Slot Explanation](./Advanced-Slot-Explanation)  
[Advanced Assignments](./Advanced-Assignments)  
[Set Selection](./Set-Selection)

## Workarounds and fixes for common problems🔧


<details>
  <summary>Fix problems with opening uinput device file</summary>

In some cases you can get error:

```log
Could not open uinput device file
Please check that you have permission to write to the device
```

This is usually caused by lack of udev rule for AntiMicroX.

There may be 3 reasons of this:

- Device settings are not applied yet. (I recommend restarting PC after installation)
- You are using version older than `3.1.7` - in this case just update AntiMicroX to the latest version.
- You installed Flatpak or AppImage version - in case of these packages udev rule can't be added by package and you have to do it by yourself (instruction below).

### Adding missing udev rule

You just have do download missing file describing uinput rule

```bash
cd /usr/lib/udev/rules.d/
sudo wget https://raw.githubusercontent.com/AntiMicroX/antimicrox/master/other/60-antimicrox-uinput.rules
```

...and reboot your PC.

Now everything should work fine.

</details>

<details>
  <summary>My gamepad/joystick/device is not detected</summary>
<br>
  In this case, you should first check whether this controller is detected by other, similar apps.
<br>
On Linux :penguin:  you can check qjoypad or jstest-gtx, but the recommended one is sdl2-jstest and controllermap (from sdl2).
<br>
On Windows you can use system utilities, Steam, or an application called SDL2 Gamepad Tool (recommended one).
<br>
If these apps detect your controller correctly, you can open a bug report for AntiMicroX.
</details>

[Methods for Disabling Joystick Reading in Linux](./Methods-for-Disabling-Joystick-Reading-in-Linux)

## Misc

[Test Edge Cases](./Test-Edge-Cases)

## Development guides

[Collecting logs](./Collecting-Logs)  
[Translating antimicrox 🇬🇧🇵🇱🇩🇪](./Translating-AntiMicroX)  
[Coding guidelines](./Coding-guidelines)  
[Release checklist](./Release-checklist)
