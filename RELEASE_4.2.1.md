# LegendPanel 4.2.1

## Watch
- Skeleton 3D shows one watch, not two, after a SteamVR restart
- Show panel, after a start with the panel hidden: opens on the wrist or in the room, whichever was used last; in the room, in front of the head
- The Panel button and the hotkey move a panel that is out of view to the front
- Trigger and grip on the watch are not passed to the screen or panel behind it
- The watch keeps its position when a screen moves at the same time
- The screens list shows every open screen, not only the first six
- The Keyboard button closes a keyboard that was opened from a screen

## Panel
- Buttons and grips work without a SteamVR room setup and while Room Setup is open
- With Hide from behind on, a released or thrown panel turns its front to the head and stays visible
- Recenter also works on a thrown panel, a panel locked to view or on a body tracker, and in Surround
- The room size slider works after a corner resize
- Panel and keyboard curve are kept after a SteamVR restart
- An open file dialog, tray menu or administrator prompt does not restart LegendPanel
- LegendPanel, when opened by hand, reconnects after a SteamVR crash
- Closing LegendPanel restores the SteamVR boundary walls set before Hide walls

## Screens
- Scroll and right-click go to the window under the laser, not the one covering it
- A drag also starts from a 2.5 cm sideways hand movement, not only from a turn of the hand
- Pin and Follow undock a docked screen first
- Loading a layout keeps docked screens attached
- Docked screens keep their place when LegendPanel starts with the panel hidden

## Key binds and settings
- Held keys are released when SteamVR closes
- Arrow, Home and End are sent as those keys, not as number pad keys
- Set key cancels after 10 seconds
- A damaged settings file is saved as info_panel.json.damaged before defaults are written
- Loading a backup applies its language and sounds right away

## Linux
- Key binds reach native Linux games and apps
- LegendPanel restarts itself until SteamVR is ready, so autostart connects on a slow start
- Clicks go to the window under the laser, not the one covering it
- Clicks land at the laser on monitors with different scaling
- Wayland: Screens > Monitors asks to share again after Cancel or Stop sharing, and shows the sharing state
- Typing enters the exact letter with several keyboard layouts active
- install-linux.sh looks for Proton in every Steam library

## Download
**LegendPanel.exe** (Windows and Linux) and **install-linux.sh** (Linux) below. VirusTotal: [0 of 70 security vendors flagged it](https://www.virustotal.com/gui/file/f6a6512148c7a54f737ec69eb9bbecb9b91fd746c0c878b5a7ed7160173974df). SHA256: `f6a6512148c7a54f737ec69eb9bbecb9b91fd746c0c878b5a7ed7160173974df`

Updating: replace LegendPanel.exe (on Linux, run install-linux.sh again). Settings are kept.
