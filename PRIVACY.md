# Permissions and privacy

Zappy asks for powerful permissions, because it listens to you and taps on your screen. This page says what each one is for and where your information goes.

## The short version

- **Zappy has no internet permission.** It cannot send anything over the internet itself. You can check this in Android's App info.
- **Your commands are recognized on your phone.** Zappy does not save sound recordings.
- **There are no accounts, ads or tracking.** The developer receives nothing from the app.
- **One optional setting involves Google.** It is off unless you choose it, and is explained below.

## When something can leave your phone

There are three cases, and all depend on what you choose:

1. **Google voice typing.** Under Settings, "Who listens when I type?" is set to **Zappy**, which works offline. If you change it to **Google**, your phone's speech service listens when you dictate text, including answers to messages. Google may then receive that sound. Commands are still recognized by Zappy on the phone.
2. **Messages you send.** When you answer a chat message and confirm it, Zappy hands your answer to that chat app, which sends it as usual. Text you dictate into any other app is also handled by that app.
3. **Screenshots and recordings.** When you ask for one, Zappy starts your phone's own screenshot or recording tool. Your phone saves the file in its usual place, and if your gallery backs up to the cloud, the file may be uploaded there. Zappy does not open or copy these files.

## What each permission is for

| Permission | Why Zappy needs it | Required? |
|---|---|---|
| Microphone | To hear your commands and what you dictate. | Yes |
| Accessibility service | To tap, slide, type, lock the phone, take screenshots and switch system toggles for you, and to know which app is open. Stats uses this to count how often you open each app. | Yes |
| Notifications | To show that Zappy is running. | Recommended |
| Run in the background, keep awake, ignore battery limits | To keep listening when Zappy is not on the screen. | Recommended |
| Vibration | For a short buzz when it hears you. You can turn this off. | No |
| Nearby devices (Bluetooth) | To limit a command to a Bluetooth device, or start listening when one connects. | Only for those features |
| Notification access | To notice chat messages so you can answer them by voice, and to keep an Inbox history. Both are off until you switch them on. | Only for those features |

Zappy can also see which apps are installed, so that you can pick one for a command. That list stays on the phone.

### More about the accessibility service

Android shows a strong warning for this one, and it is right to. It would allow Zappy to read what is on your screen. Zappy uses that ability **only while one of these commands runs**:

- **System toggles.** Zappy opens the pull-down panel, looks for the toggle you named, presses it and closes the panel. "Read my panel" does the same to list your toggles.
- **Screen recording.** Zappy looks for the start or stop button in the panel and in your phone's recording window.
- **Find a word and tap it.** Zappy looks through the text of the app that is open for the word you chose, and taps it. This is off until you allow it, and you can take that back in Set-up. It leaves out password fields and what you typed into text boxes. It keeps nothing of what it read.

While it looks for a button, Zappy may pass over other text in that panel, such as a notification. It keeps only the names of your toggles, on your phone. Apart from "Find a word and tap it", it does not read the contents of other apps.

When Zappy types for you, it also looks at up to two characters before the cursor, to get spaces and capital letters right.

If no text box is open, Zappy copies what you dictated to the clipboard so that you can paste it.

### More about notification access

Android gives an app with this access all of your notifications, not only chats. What Zappy does with them depends on two switches, and both are off when you install it:

- **Answer messages.** Zappy looks for chat messages you can reply to and lets you answer them. You can pick which apps this works for. This feature does not save the messages.
- **Inbox history.** Zappy saves the sender, text and time of notifications, but only from the apps you pick. A saved message stays in the history even if the sender deletes it later. Entries older than 5 days are deleted, and "Clear it all" deletes everything right away.

The history stays in Zappy's private storage on your phone, but anyone who can open Zappy on your unlocked phone can read it. It holds other people's messages too, so think about which apps you pick, and leave out banking apps and apps that send you login codes.

While either switch is on, Zappy also remembers which apps send chat messages, so that it can list messaging apps first. It saves only the names of those apps, and "Clear it all" deletes that list too.

With both switches off, Zappy ignores all notifications. When you switch the history off, Zappy asks whether to delete the messages it kept. If you keep them, you can still delete them later in Set-up. You can take the access away in Android's settings at any time.

### More about Stats

Stats counts, for each day, how often you open each app and how often you say each command and its words. It is on when you install Zappy, and it keeps the last 30 days. The "Frequently used apps" page uses these counts to suggest commands. It knows which app came to the front, not what you did in it.

The counts stay on your phone. You can stop the counting or clear it at the bottom of the Stats screen.

## When Zappy is listening

- Zappy listens for all your commands while it is switched on, also when you use other apps. Android shows its microphone sign during that time.
- After it hears a command, it accepts more commands without "Zappy" for 5 seconds. You can change this with "Listening timer" under Settings.
- With the screen locked or off, it listens only if you have commands of the "Control my phone" kind, such as skipping a song. You can turn this off under Settings with "Listen on the lock screen".
- It steps aside during calls and voice chats, unless you turn that off.
- **When you switch Zappy off, it still listens for a few commands.** At first these are Lock phone and Flashlight, so you can lock your phone at any time. You pick which ones under "Works while I'm off". Switch that off too, and Zappy does not use the microphone while it is off.
- You can hide Zappy's own notification in Android's settings. Zappy keeps listening when it is hidden, and Android still shows its microphone sign.

## What is saved on your phone

Your commands, their words and tap positions, your settings, the Bluetooth devices you picked, what Zappy learned about how you say words (as text, not sound), the Stats counts, the Inbox history if you switch it on, the names of apps that send chat messages while one of those features is on, the names of your system toggles, small copies of pictures you pick for the widget, and your nickname and birthday if you enter them.

This stays in Zappy's private storage and is left out of Android's backups. Uninstalling Zappy deletes it.

## Questions

Open an issue on this page. Issues are public, so please leave out anything private.
