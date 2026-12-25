<div align="center">

# Fingertips

**Pause a lecture, mute your speakers, or switch windows without leaving the trackpad.**

[**Download for Apple Silicon ↓**](https://github.com/ashnab27/Fingertips-Releases/releases/download/v1.6.4/Fingertips-1.6.4-Mac-arm64.zip) · [All releases](https://github.com/ashnab27/Fingertips-Releases/releases) · [Report a bug](https://github.com/ashnab27/Fingertips-Releases/issues/new)

macOS 13 or later · Apple Silicon · Menu bar app

</div>

When you’re taking notes during a lecture, pausing the video can mean finding the right tab, reaching for a media key, then getting back to your notes. Fingertips lets you put **Play / pause** at the top of your trackpad. Double-tap there with one finger to control the active media player while you keep writing.

![Fingertips recognizes a top-middle double tap mapped to Play or pause. The left corner opens Mission Control and the right toggles mute.](images/top-taps.jpg)

## Try it in a minute

1. **Install.** Unzip the Mac download, drag Fingertips into Applications and open it. The 1.6.4 build is ad hoc signed and hasn’t been notarized by Apple. macOS may block it.
2. **Choose the gesture.** Open **Top taps**. In the **Top middle** row, choose **Native actions → Play / pause**. The slider changes how wide the target is.
3. **Practice.** Click **Demo**, then tap twice in the highlighted area. Lift your finger fully between taps. Look for **Matched → Play / pause**.
4. **Click Save, then Exit.** Start a video and try the gesture again. The hand icon in the menu bar lets you reopen the editor, pause gestures or quit.

> [!IMPORTANT]
> While the editor is open, gestures run in practice mode. **Test** runs the selected action immediately. **Exit** closes the editor and activates saved gestures. **Quit** stops Fingertips.

## What would you like to do faster?

| When you want to… | Try this | What happens |
| --- | --- | --- |
| Find a window behind other apps | Double-tap with two fingers | Mission Control shows your windows |
| Open a file you just downloaded | Double-tap with three fingers | Finder opens Downloads |
| Silence your speakers | Double-tap the top right with one finger | Output audio toggles on or off. Your microphone is unchanged |
| Adjust the screen in a dark room | Slide one finger along the left edge | Built-in display brightness changes |
| Turn down a loud video | Slide along the right edge | Output volume changes |
| Skip a track | Swipe right along the bottom | The active player advances if it supports skipping |

These are starting settings. The first screenshot shows a customized top row. The top left and middle start unassigned, and the top right starts with mute.

## Give each gesture a job

Choose **Double tap**, **Triple tap** or **Hold**, then pick two, three or four fingers. Each combination gets its own action. For example, keep two fingers for switching windows and use a three-finger hold to open your notes app.

![Practice screen with separate two-, three- and four-finger assignments for Mission Control, Downloads and Desktop](images/practice.jpg)

- **Apps and websites** open a chosen application or URL.
- **Keyboard** records shortcuts and sequences with up to seven keys total and adjustable delays. Choose **Apple Shortcut** to run a named shortcut from the Shortcuts app.
- **Top taps** give you three one-finger targets. The outer areas each span 4–20% of the trackpad width. The center spans 4–50%. **Reset widths** keeps your actions.
- **Smart palm rejection** filters stray touches while you type. Lower it if deliberate gestures are missed. Raise it if resting your hand triggers actions.

## Choose which way to swipe

In **Bottom edge**, resize the highlighted strip and choose a direction. Lift your finger between tracks. The side strips take priority near the bottom corners.

| Direction | Swipe left | Swipe right |
| --- | --- | --- |
| Natural | Previous | Next |
| Inverted | Next | Previous |

![Bottom edge settings showing the highlighted swipe strip, Natural direction and a preview of the Next action](images/swipes.jpg)

## If a gesture doesn’t work

<details>
<summary><strong>The preview works, but the action doesn’t run</strong></summary>

Save and exit the editor. Check the hand menu to make sure gestures are active. For keyboard shortcuts, open **Settings → Permissions** and check Accessibility. If macOS still blocks key delivery, quit and reopen the copy in Applications.

</details>

<details>
<summary><strong>Media, brightness or trackpad input isn’t responding</strong></summary>

Start playback first. Media actions follow the active macOS player, and some players require Accessibility or lack track skipping. Display and volume controls depend on the hardware. If touch input stops, try **Settings → Reconnect Trackpad**. Fingertips uses private macOS interfaces that may change with system updates.

</details>

<details>
<summary><strong>How do I keep Fingertips running and get updates?</strong></summary>

Enable **Launch at login** in Settings. Under **Settings → Updates**, turn on release notifications, save and allow macOS notifications. Fingertips checks about every 30 minutes while running. **Update Now** opens the download in your browser. Quit the old copy before replacing it in Applications.

For older installations with a blank feed, paste this address into Updates and save.

```text
https://github.com/ashnab27/Fingertips-Releases/releases/latest/download/latest.json
```

</details>

---

**[Get the latest release](https://github.com/ashnab27/Fingertips-Releases/releases/latest)** · Choose the Mac arm64 ZIP under **Assets**. GitHub’s source archives contain the files from this distribution repository.
