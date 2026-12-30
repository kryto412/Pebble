<p align="center"><img src="pictures/logo.svg" width="96" alt="Pebble logo"></p>

<h1 align="center">Pebble</h1>

<p align="center">A small tab at the top of your Windows screen. Point at it and it opens into your music, clipboard, apps, study plan and more.</p>

<p align="center"><a href="https://github.com/kryto412/Pebble/releases"><b>Download for Windows 11</b></a> · free · 5.5 MB · test version<br><a href="#linux"><b>Early version for Linux</b></a> · Ubuntu 24.04, Mint 22, Debian 13 or newer</p>

<p align="center"><img src="pictures/demo.webp" width="800" alt="A 15-second demo: a game opens during a study round and Pebble minimizes it, one shortcut starts Study mode, and a spoken Uzbek sentence appears as text"><br><sub><a href="https://github.com/kryto412/Pebble/raw/main/pictures/demo.mp4">Download it with sound</a> (2.8 MB). This is an animation: Pebble's panels are its real screens, the desktop around them is drawn, and the voice is AI-made.</sub></p>

<p align="center"><img src="pictures/home.png" width="640" alt="Pebble open at the top of the screen: a night sky with a full moon, a large clock, the next lesson, volume, music and quick switches"></p>

The sky on Home follows your real time, weather and moon. It snows there when it snows outside.

<img src="pictures/home-snow.png" width="560" alt="The same Home page on a snowy day">

## What it does

**Music.** Shows what is playing in most music apps and browsers, with the cover and, when they can be found, the words of the song.

<img src="pictures/music.png" width="560" alt="The Media tab with a round cover and large song words">

**Clipboard.** Keeps the last things you copied as cards: text, links, pictures, even colours. Click one to copy it again, or pin it.

<img src="pictures/clipboard.png" width="560" alt="The Clipboard tab with cards for text, a link and a colour">

**Calendar.** Type "physics friday 15:00" and it is planned. Month and week, repeating events, reminders before they start, and a Join button for online meetings. You can connect a Google, Outlook or Apple calendar with its private link.

<img src="pictures/calendar.png" width="560" alt="The Calendar tab: a month with coloured dots and today's three events">

**Dock (Windows, off at first).** Your apps, music and clock on floating glass at the bottom, in place of the Windows taskbar. It slides away when a window needs the room and comes back when you rest the cursor at the bottom edge. It is new and can still have bugs; you can switch it on in Studio.

If your taskbar is missing after you ended Pebble in Task Manager with the dock on, start Pebble again, or sign out of Windows and back in.

<img src="pictures/dock.png" width="720" alt="The dock: three glass pieces with a song, app icons and a clock">

**Study.** Press Alt+Shift+S and a focus round starts: notifications go quiet, and the island shows today's homework and your next exam. A guard brings you back when you open an app or site you listed. Mark homework on your screen, and Pebble fills in the task and its date. A small creature grows with every hour of focus, and you can set a goal for the week and share a picture of it. (The study round, guard, creature and weekly picture are on Windows only.)

<img src="pictures/study.png" width="560" alt="The Study page: 12 days until a physics exam">

**Modes.** Work, Study, Gaming, Movie, Call, Presenting, Night, or your own. One click changes the look, Home, pop-ups and Windows, and a mode can also mute the microphone, open your apps or start at a set time. (Windows only.)

**Screen time and breaks.** See which apps took your day, get a reminder to rest your eyes, and let a sleep timer pause your music at night. Screen time is off until you turn it on, and it stays on your PC. (Windows only.)

**Coding agents.** If you use Claude Code, Pebble shows what it is doing and lets you allow or deny its requests. On Windows it also shows how much of your 5-hour and weekly limits is used, for Claude Code, Codex and Antigravity.

<img src="pictures/agents.png" width="560" alt="A request from Claude Code with large Deny and Allow buttons">

There is also an app launcher, a shelf for files, desktop widgets, notifications on the island, a wheel of apps under your cursor, window layouts, voice typing in Uzbek, Russian and English, video wallpapers, a full-screen clock, and a shortcut (Alt+Shift+L) that fixes text typed in the wrong keyboard layout between English and Russian.

## Make it yours

Pebble Studio holds every setting. Choose from ten themes, including one that takes its colours from your wallpaper, and put Pebble at the top, bottom, left or right of the screen. Turn off the parts you don't need.

<img src="pictures/studio.png" width="720" alt="Pebble Studio with the island in the middle and lines leading to its settings">

## Install

1. Download `Pebble_0.3.2_x64-setup.exe` from [Releases](https://github.com/kryto412/Pebble/releases).
2. Windows will probably say **"Windows protected your PC"**. Pebble is new and is not signed with a paid certificate yet, so Windows does not know it. If you trust it, choose **More info**, then **Run anyway**.
3. Open Pebble from the Start menu. The first time, a short setup lets you choose a theme and your tabs. Turn on **Clipboard** there if you want it; it is not shown at first.
4. Rest the cursor on the small tab at the top middle of your screen. Pebble opens, and closes again when you move away. Clicking the tab or pressing **Alt+Shift+K** opens it too.

Does it open when you don't want it to? Right-click the Pebble icon near the Windows clock, choose **Open Studio**, then **Island > Mouse > Open the island**, and pick **Clicking** instead of **Moving the cursor**. The Studio picture above shows it set to Clicking.

On PCs with Smart App Control turned on, Windows may block Pebble completely. Please don't turn that protection off just for Pebble.

To remove it, open **Windows Settings > Apps**. Your normal taskbar comes back. If you connected Claude Code, press Disconnect in Studio first.

## Linux

This is an early version with fewer parts than on Windows. It has the island with music, sound, clipboard, calendar, study plan, weather, timers, apps, batteries, Claude Code requests and Pebble Studio.

1. Download `pebble-island_0.2.2_amd64.deb` from [Pebble 0.2.2 for Linux](https://github.com/kryto412/Pebble/releases/tag/v0.2.2-linux).
2. Open it with your software installer, or type `sudo apt install ./pebble-island_0.2.2_amd64.deb` in the folder where it is.
3. Open **Pebble** from your apps and point at the small tab at the top of the screen.

To remove it, type `sudo apt remove pebble-island`.

**Know this first:**
- It was only tested on Ubuntu 26.04 with a virtual X11 screen. It should run on the other systems named above, but nobody has tried it on them or on a real Linux computer yet.
- On Wayland, which many new systems use, apps can't choose where their windows stand, so the tab may appear in the wrong place. Signing in with an "Xorg" or "X11" session helps, if your system offers one.
- Voice typing, screen tools, desktop widgets, the wheel, the dock, video wallpapers and notifications from other apps are not there.

## What stays on your PC

Your clipboard, notifications and voice recordings stay on your PC. There is no account and there are no ads. These parts use the internet: weather, song words, exchange rates, translation, a calendar you connect, the use limits of your coding agents, a daily check for a newer version, and downloading the voice typing files.

## This is a test version

Pebble has been tested on very few PCs, nearly all with Windows 11. If you have ten minutes, try the list below and tell me what happened.

### What to try

- [ ] **Install.** Follow the steps above. Did Windows let you, and did the setup window open?
- [ ] **Open.** Rest the cursor on the tab, then move away. Does it open and close when you expect? Try Alt+Shift+K too.
- [ ] **Music.** Play a song in your music app or browser and open the **Media** tab. Are the name and cover right? Do pause and next work?
- [ ] **Clipboard.** Turn on its tab in **Studio > Island > Tabs**. Copy some text, a link and a picture, then click an older card and paste it somewhere.
- [ ] **Calendar.** In the **Calendar** tab, type `physics friday 15:00` and press Enter. Is it on the right day and time?
- [ ] **Dock (Windows only).** Turn it on in **Studio > Dock > Show the dock**. Open an app from it, make a window full size, then rest the cursor at the bottom edge. Turn it off again: does your normal taskbar come back?

### Report a problem

[Open an issue](https://github.com/kryto412/Pebble/issues/new) (you need a free GitHub account) and write:

- what you did, what you expected and what happened instead
- your Pebble version, from **Studio > About**, and which Windows or Linux version you have
- a screenshot, if it shows the problem

**Studio > Logs** shows what Pebble noted down. Copy the lines from around that time if you can. Issues are public, so remove anything private from the lines and the picture first.

No problems? These answers help too: What did you try first? What confused you? Is it still on after three days?

Pebble is free to use. Its source code is not public.

The pictures show made-up sample data.
