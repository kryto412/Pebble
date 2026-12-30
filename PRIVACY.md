# Pebble Desktop privacy policy

**Publisher:** Kryto  
**Contact:** https://github.com/kryto412/Pebble/issues (everyone can read it, so do not write private details there)  
**Valid from:** the release of Pebble 0.3.2

Pebble Desktop is the Microsoft Store version of Pebble. Inside the app and on this page it is called Pebble. This page is for both versions, the one from the Microsoft Store and the one from outside it. Where they differ, it says so.

## In short

- Pebble has no account, no ads and no usage statistics. It has no server of its own, so Pebble sends nothing to its makers. (The Microsoft Store shows publishers general numbers about downloads and crashes; that is Microsoft's service.)
- Your clipboard, notifications and voice recordings are used on your PC. Pebble does not send them anywhere, except for the actions you start yourself that are listed below.
- Some features ask a service on the internet for something, such as the weather. Each one is listed below with what it is sent.
- **Song lyrics are on from the start:** while the Media feature is on, the title, artist, album and length of each new song go to a lyrics service. You can switch this off in Studio, under Packs, with "Look up lyrics online".

## What Pebble reads on your PC

| What | When | What is kept |
| --- | --- | --- |
| **Clipboard:** text, links and pictures | While Clipboard is on (on from the start). Items that a program marks as private, as many password managers do, are skipped. | The newest 25 items and up to 50 pinned ones, in Pebble's folder. They are not encrypted. |
| **Notifications:** app, text and time | Only after you switch on Notifications or "Catch login codes" and allow it in Windows. | The newest 30, in memory only, until Pebble closes. Login codes are shown and not saved. Pebble saves only the fact that Telegram has sent a notification, so that it stops showing a tip about it. |
| **Microphone** | While you dictate. | The recording is a temporary file on your PC and is deleted after it became text. The last 20 texts stay in memory until Pebble closes. |
| **Audio files** you choose to turn into text | When you choose one. | The same as for dictation; your own file is not changed. |
| **Location** | Only after you switch on "Use my location". Windows can refuse it. | Not saved as a position. The last forecast is saved. |
| **Screen** | When you take a screenshot, read text, add homework from the screen, have text read aloud, pick a color or record. | Pictures and videos where you choose to save them. The list of recent ones is in memory only. Text for homework and for reading aloud is read on your PC; reading aloud uses only voices installed on it. |
| **Music and video that is playing:** title, artist, album, cover | While Media is on (on from the start). | Lyrics that were found, in Pebble's folder. |
| **Songs and pictures** in a folder or file you choose, for the player, widgets and wallpaper | After you choose them. | Where they are, in the settings. The files are not copied or changed. |
| **Your Windows wallpaper** | For the colours of the "wallpaper" theme and previews. | At most one copy of the picture on your PC. |
| **Calendars** you connect or import, and your own events | After you add them. | Your events and calendar files, in Pebble's folder. Private calendar links are encrypted for your Windows account. |
| **Tasks, homework, exams, notes and reminders** | When you add them, also through an exam plan. | In Pebble's folder. |
| **Study goal and focus rounds:** your weekly goal, when a round ended, how long it was, and your total focus time | When you set a goal or finish a round. | In Pebble's folder. A running timer is saved there too, until it ends. |
| **Weekly card:** a picture with your study numbers | When you make one. | Only where you save it, or in the clipboard if you copy it. Pebble does not post or send it. |
| **Files you put on the shelf** | When you drop them there. | The path of the file, not a copy. |
| **Installed apps and games, file names in your own folders, and browser bookmarks** | For the search window. | Not saved and not sent. Pinned apps are saved in the settings. |
| **Mouse clicks and the Esc, Tab, Alt and Windows keys** | Only while the search window is open, so that it can close when you go elsewhere. | Not saved and not sent. |
| **Open windows:** program names and positions | For the quick wheel, window layouts and profiles. | Layouts you save: program names and positions, without window titles. |
| **The window in front:** program name and, for browsers, its title | Only while a focus round runs and the distraction guard is on, to compare them with the apps and words you listed. | Not saved, not written to the log and not sent. Your list of apps and words is in the settings. |
| **Screen time:** the program in front, and whether the mouse or keyboard was used lately | Only after you switch on "Count screen time". Eye breaks, when you switch them on, use only the time and whether you are at the PC. | Program names and how long each was in front, by day, for two weeks, in Pebble's folder. No window titles or sites. Not sent. You can delete it in Studio, under Screen time. |
| **Windows' own list of games** | Only while the Gaming pack and "Show the island over games" are on and something fills the screen, to tell a game from a video. | Not saved and not sent. |
| **Coding tools** (Claude Code, Codex, Gemini): status, folder name, conversation name and what a tool asks permission for | Only after you connect one. The use limits of Codex are read from its own files whenever Pebble shows them, also without connecting. While the Agents page is open, Pebble also starts Claude Code and Google Antigravity, if they are installed, to ask how much of your use limits is gone. The Store version asks Claude Code only after you connect Claude, and Antigravity only after you connect Gemini. The version from outside the Store asks Claude Code after you connect any coding tool, and Antigravity also without connecting. For a notification from Claude's app, Pebble looks in that app's files on your PC to find the conversation it belongs to. | A random key for the connection. Status and use limits stay in memory. Pebble adds its entries to that tool's settings file and takes them out when you disconnect. |
| **Battery, sound, network and Bluetooth devices** | For the status displays. | Not saved and not sent. |

Pebble also writes a log of errors and events so that problems can be found. Log files older than 7 days are deleted when Pebble starts. Pebble does not write clipboard contents, notification texts or login codes to it. An error can name a file or app that did not open. The log stays on your PC.

## Internet services

These services receive your IP address, as with every connection, and what is listed here. They have their own privacy rules.

| Service | When | What it is sent |
| --- | --- | --- |
| **lrclib.net** (lyrics) | When a new song plays while Media is on, unless its lyrics are already saved. Never while "Look up lyrics online" is off. | Title, artist, album and length of the song. |
| **open-meteo.com** (weather, rain warning) | After you choose a city or switch on your location. The rain warning asks about every 30 minutes. | The city name you typed, or your position rounded to about 1 km. |
| **cbu.uz**, Central Bank of Uzbekistan (exchange rates) | When you use currency conversion or a currency widget, at most once a day after it worked. | Nothing about you or the amounts. |
| **api.github.com** (newer version of Pebble) | Only in the version from outside the Store: once a day, unless "Check for updates" in Studio, About is off. Nothing is downloaded or installed. | Nothing about you; the request names the app "Pebble". |
| **huggingface.co** (speech models) | When you download a model for voice typing. | Nothing but the request for the file. Your voice is not sent. |
| **github.com** (the program that runs the speech models) | Only in the version from outside the Store, when you download a model for voice typing. The Store version brings its speech program along. | Nothing but the request for the file. Your voice is not sent. |
| **Your calendar's provider**, for example Google, Outlook or iCloud | After you connect a calendar link; read again about every 30 minutes while it is needed. | The private link you gave. |
| **The address of a download** you enter in Tools | When you start it. | The request for that file. |

Some actions open your browser or another app, which then follows its own rules:

- **Google Translate:** after you confirm it, the text read from your screen is sent to translate.google.com as part of the address.
- **Google Calendar:** when you copy one of your events there, its title, time, place, repetition and notes are part of the address.
- **Links, sites and meeting links** that you click.

To answer how much of your use limits is gone, **Claude Code** and **Google Antigravity** ask their makers, Anthropic and Google, with your own sign-in to them. Pebble does not see that sign-in and sends no message or other text of yours.

If you use **KDE Connect**, Pebble gives it the files or text that you choose to send to your own phone. KDE Connect is a separate program.

Pebble's windows are drawn with Microsoft Edge WebView2, a part of Windows from Microsoft. Microsoft's privacy statement applies to it.

## Where your data is and how to delete it

The Store version keeps its files in a folder named `Pebble Store` in your Windows profile's app data. Windows keeps them in a private place for that app and deletes them when you uninstall it. The version from outside the Store uses `%AppData%\Pebble`; its files stay there until you delete that folder. The Store version does not read or change that folder.

You can also delete things inside Pebble: clipboard items, calendars, events, tasks and connections. Screenshots, videos and downloads you saved yourself stay where you saved them.

You can take back access to notifications, the microphone and the location at any time in Windows Settings, under Privacy & security. Each feature can be switched off in Pebble's Studio.

## Changes

If Pebble starts to read or send something new, this page is changed before that version is published.
