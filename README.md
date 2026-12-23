# Instyx Roblox Account & Instance Manager

Instyx manages saved Roblox accounts, launches games, and arranges Roblox clients as separate native Windows windows. Roblox is not embedded in the Instyx interface; clients remain interactive top-level windows so normal mouse and keyboard input continues to work.

## Install Instyx

Run **Instyx-Setup.exe** and follow the installer prompts. The installer installs Instyx for the current Windows user, adds a Start Menu shortcut, and optionally adds a desktop shortcut. It does not require Python or command-line use. Uninstalling Instyx does not remove its account data from `%APPDATA%\RobloxFleetManager`.

The app is packaged for 64-bit Windows and requires the Microsoft Edge WebView2 Runtime, which is commonly installed with Windows or Microsoft Edge.

## Window management

- The optional Instance Workspace is enabled by default and can be turned off in Settings. When enabled, Instyx automatically tiles detected Roblox windows on the selected display as instances start and stop.
- Multi-account launches are queued: Instyx waits for each new Roblox client process before proceeding, then applies the configured launch stagger. Roblox's actual game-loading time can still vary.
- Multi-instance launching releases the recognized Roblox singleton event when possible. Roblox does not officially support multiple desktop clients, and client updates may still prevent this workaround from working.
- Instances can be arranged, moved, and resized in Window Manager.
- Window Manager can resize Roblox below its usual minimum by suppressing the size-change message Roblox uses to enforce it; clients remain standard native windows.
- Roblox keeps its original window title, icon, and Windows title bar. Instyx does not rebrand or restyle Roblox windows.
- Windows controls the native title bar appearance, which can vary by Windows version and system settings.

## Notifications and appearance

Set a workspace name in the first-run prompt or Settings. Settings also provide dark/light themes, an accent color, and controls for desktop notifications and instance start/end notices. Notices can include an account avatar, the associated game, launch time, and approximate elapsed time when the client ends.

Windows does not reliably expose whether a Roblox session ended because of a kick, disconnect, or manual close. Instyx therefore reports that a client ended and does not claim to identify kicks. Account and game attribution is best-effort for clients launched by Instyx.

## Optional anti-kick input

The anti-kick option is off by default. If enabled, Instyx periodically brings an associated Roblox window to the foreground and sends the selected mouse nudge, Space, or I/O input. Mouse nudge is the default; Space and I/O can affect gameplay. This is not background input: it can briefly take focus, move the cursor, or be refused by Windows, and it cannot guarantee that Roblox will not disconnect an inactive session.

## Platform

Roblox process and window management requires Windows. Roblox behavior, small-window rendering, notification delivery, and anti-kick input should be validated on the user's Windows system with a live Roblox client.

<img width="1917" height="1047" alt="image" src="https://github.com/user-attachments/assets/a985bbc0-9334-476e-b38c-b63d65d166d0" />

<img width="1916" height="1045" alt="image" src="https://github.com/user-attachments/assets/8718660a-8b60-4f08-b9d8-2edb4e4da856" />

<img width="1917" height="1045" alt="image" src="https://github.com/user-attachments/assets/6a5c5e4e-0ab1-47de-881a-ef7e1016b547" />

