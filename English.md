# CupShift — Your desktop companion for Codex

[简体中文](README.md) · [繁體中文](Traditional.md) · **English**

**Keep Codex on your second monitor and a little cup on your main screen.** Click the cup to mute your mic, silence voice playback, or bring your current chat back into view.

[**Download for Windows x64**](https://github.com/Designer-KAIRO/CupShift-for-Codex/releases/latest/download/CupShift-Windows-x64.zip) · [Release notes and checksum](https://github.com/Designer-KAIRO/CupShift-for-Codex/releases/latest)

**[What’s new in v0.4.0](Updates.md#en)** · Check your remaining Codex allowance with one click

![Clicking the bubble tea cup to mute the microphone, silence playback and return to the existing Codex window](desktop-en.gif)

I use two monitors. Codex sits on the left, and I work on the right. When the voice bubble moved between tasks, I found myself hunting for the mute button. I made CupShift so my mouse could always go to the same spot.

| Click the cup | What happens |
| --- | --- |
| **Codex** | Brings the existing main window forward and maximizes it. The selected conversation stays open. |
| **Mute / Unmute** | Controls your microphone for the call. The dot turns gray when muted and red when live. You can still hear Codex. |
| **Silence / Sound** | Turns Codex voice playback off or on. Your microphone and system volume stay as they were. |
| **Games** | Opens four short games. Press **Esc** to return to your cup. |

*The demo uses the actual pet and controls with a simulated desktop, Codex window and call states.*

## Check your remaining Codex allowance with one click

I keep Codex on my second monitor. When an update prompt appears, it can cover the shortcut I use to check my limits. Before starting a long task, I want to see how much I have left without switching screens. Now I can click the cup on my main monitor.

![Example with 68% left for the week on the left and 36% for five hours plus 72% for the week on the right](quota-en.png)

*The previews use simulated limits and levels.*

**Orange shows XP. Green shows how much Codex usage you have left.** A weekly limit gets the full row. When both limits apply, the shorter bar on the left shows the **five-hour** allowance and the longer bar on the right shows the **weekly** allowance. Each has its own percentage.

Click the green row to refresh. Right-click the cup or its system tray icon and open **Codex remaining** to see when each limit resets in your local time.

## Your first medal

Click your cup to see the XP bar above the four controls. Click the medal to open **Level progress** and see how much mic time you need for the next level. Switch between cups, bears and classic companions without losing progress.

![The toolbar shows XP, a sprout medal unlocks at level 10, and Stage 2 starts at level 1 with a new frame.](growth-en.gif)

Your first level-up takes 5 minutes with the mic on in a Codex call. Each level takes one more minute. Every 10 levels brings a medal and a chime. After level 100, the next stage starts at level 1. Muting the mic pauses progress. CupShift does not record audio.

*The previews use simulated levels and mic states.*

## Quick start

1. On Windows 10 or 11 x64, download `CupShift-Windows-x64.zip`. GitHub's automatic “Source code” archives contain only the guides and previews.
2. Extract the whole folder, keep its files together and run `CupShift.exe`. To upgrade, quit the old version from the system tray first. Your preferences and high scores carry over.
3. Pick a cup and select **Back to desktop**. Drag it into place. Click for controls or right-click for the menu. Double-click the tray icon to reopen the panel.
4. Open the gear in the upper right. The first setting, **Language**, switches between English, 简体中文 and 繁體中文 immediately. Your choice is saved. Messages from Codex keep their original wording.

CupShift requires .NET Framework 4.8 and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The portable build is unsigned. No API key is required. It does not add itself to startup. Choose **Quit CupShift** in the tray menu to exit.

## Who’s on duty?

![Seven drinks in the CupShift panel](panel-en.png)

Pick one of seven drinks or set them to rotate on a timer. Right-click the cup to play **Desk Duel** or **The Spill**, or let it sip a soda, grab a snack, put on headphones or take a nap. You can turn off **Shift sounds** independently. **Classics** includes six bears and twelve original companions.

![Four cups taking a break with a soda, a doughnut, music and a nap](daily-en.gif)

## Using Codex

The pet and games work on their own. For voice controls, sign in to the Codex desktop app for Windows and enable its native mini bar. Start and end calls in Codex.

- **Mic indicator.** No dot means the call is inactive or CupShift cannot read its status. The dot reflects the mic switch, even when the cup is typing.
- **Headset.** During a call, the cup wears a headset and occasionally nods when the mic is on. This is a preset animation. When a task starts, the cup puts the headset away and types. If the call continues, the headset comes back when the task ends.
- **Notifications.** Click a mirrored bubble to return to Codex. Make choices and approve requests there. You can disable **Sync Codex bubbles** before sharing your screen.
- **Placement.** By default, the cup stays where you drag it. Enable **Follow Codex mini bar** to show the gap setting. Drag the cup to restore independent placement.

CupShift is an independent project. Integration depends on your Codex version, interface language and accessible native controls. Some controls may be unavailable.

## Take a break

Click the fish to choose a game. Switching windows pauses play. Press **Esc** or right-click to exit immediately.

![Cloud Hop, Star Wing, Valley Flight and Twin Rush in their small desktop windows](games-en.png)

| Game | Time | Controls |
| --- | --- | --- |
| Cloud Hop | 90 s | Click or press Space to jump over walls and gaps and collect stars. |
| Star Wing | 120 s | Steer with your mouse or arrow keys. Dodge shots and collect health and weapon upgrades. Firing is automatic. |
| Valley Flight | 60 s | Click or press Space to flap through the gaps. |
| Twin Rush | 90 s | Steer with your mouse or arrow keys. Auto-aim handles firing. Pick up rockets, a Gatling gun or other boosts for five seconds. |

## Local data and links

Preferences, level progress, scores and the WebView2 cache stay in `%LOCALAPPDATA%\CupShift`. For integration, CupShift reads local Codex activity, mini bar position, visible notices and voice controls. It does not record audio or monitor global keystrokes. The Kairo promotional link in the panel and tray opens in your default browser when clicked.

This repository publishes guides, previews and Windows downloads only. Third-party licenses and sound credits are included in the ZIP.
