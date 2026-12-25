<div align="center">

<img src="screenshots/logo.png" alt="PixelyChat logo" width="120" height="120">

# PixelyChat

### Less juggling. More streaming.

Read Twitch, YouTube, Kick and TikTok chat in one place,<br>
with alerts, widgets, games and a talking Companion built in. **Free forever.**

[![Latest release](https://img.shields.io/github/v/release/pixieontv/pixelychat-releases?label=latest%20release&color=9146FF)](https://github.com/pixieontv/pixelychat-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/pixieontv/pixelychat-releases/total?color=6f42c1)](https://github.com/pixieontv/pixelychat-releases/releases)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/NjC9cUgdfQ)

**[Download](#download)** · [Watch the tour](https://www.youtube.com/watch?v=S1h-QQsdYO0) · [Website](https://www.pixelychat.com) · [What's new](https://www.pixelychat.com/news/) · [Manual](https://www.pixelychat.com/manual/) · [Themes](https://www.pixelychat.com/themes/) · [FAQ](#faq)

<img src="screenshots/dashboard.webp" alt="PixelyChat Dashboard with Twitch, YouTube, Kick and TikTok chat in one feed, viewers per platform and stream controls" width="100%">

</div>

## Download

| | Download | Good to know |
|---|---|---|
| **Windows** | [Microsoft Store](https://apps.microsoft.com/detail/9MX361W4VSFS) (recommended)<br>or the `.exe` from [Releases](https://github.com/pixieontv/pixelychat-releases/releases/latest) | The Store version updates automatically and shows no SmartScreen warning. If the `.exe` shows one, click **More info → Run anyway**. |
| **macOS** | `.dmg` from [Releases](https://github.com/pixieontv/pixelychat-releases/releases/latest) | One download for Intel and Apple Silicon. If macOS blocks the first launch, open **System Settings → Privacy & Security** and choose **Open Anyway**. |
| **Linux** | `.deb`, `.rpm` or `.pkg.tar.zst` from [Releases](https://github.com/pixieontv/pixelychat-releases/releases/latest) | `.deb` for Ubuntu and Debian, `.rpm` for Fedora and RHEL, both for x86_64 and ARM64. `.pkg.tar.zst` for Arch and CachyOS (x86_64): install or update it with `sudo pacman -U`. |

This repository hosts the finished downloads. PixelyChat's source code is in a private repository.

## Features

[Chat](#chat) · [On stream](#on-stream) · [Audience](#audience) · [Dashboard](#dashboard) · [Sidekicks](#sidekicks) · [Pilot](#pilot) · [Integrations](#integrations)

### Chat

**Every conversation. One place.** Read, listen, translate and moderate without switching windows.

<table>
<tr>
<td width="50%" valign="top">
<img src="screenshots/one-feed.webp" alt="Messages from all four platforms in one feed, with subs, gifts and cheers highlighted" width="100%">

**One feed**<br>All four chats run in one feed, and subs, gifts and donations stand out.
</td>
<td width="50%" valign="top">
<img src="screenshots/translate.webp" alt="Chat messages translated into English with the original next to them" width="100%">

**Live translation**<br>Messages in other languages are translated into yours. The original can stay right next to it.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/on-screen-chat.webp" alt="On-Screen Chat on top of a game" width="100%">

**On-Screen Chat**<br>Chat and events on top of your game, so you never have to alt-tab. Only you see it, not your viewers.
</td>
<td width="50%" valign="top">
<img src="screenshots/tts.webp" alt="Speech settings with voice, speed and volume" width="100%">

**Text-to-Speech**<br>Natural voices read chat aloud. Pick the platforms, users and limits, so a raid can't start a five-minute backlog.
</td>
</tr>
</table>

- **Moderation:** delete messages, time out or block users without leaving the app
- **Two YouTube broadcasts:** stream horizontal and vertical separately, and both chats land in one feed
- **Spoken Names:** choose how a viewer's name is read out, or give your regulars their own voice
- **Chat Dock and Action Dock** for OBS, in the PixelyChat style, OBS Dark, OBS Light or your own colors
- **Emotes** from 7TV, BTTV and FrankerFaceZ

### On stream

**Make it look like your stream.** Bring chat, alerts and widgets into OBS or Streamlabs once. Every change after that shows up live.

<table>
<tr>
<td width="50%" valign="top">
<img src="screenshots/alerts.webp" alt="Raid, follow, sub and gift alerts in four themes" width="100%">

**Alerts**<br>Follows, subs, gifts, raids and Hype Trains, with themes, sounds and media you set per event.
</td>
<td width="50%" valign="top">
<img src="screenshots/chat-styles.webp" alt="The same chat in four chat styles" width="100%">

**Chat styles**<br>Neon, code brackets, cherry blossoms or hot lava. Pick one, paste one link into OBS and you're done.
</td>
</tr>
</table>
<table>
<tr>
<td width="33%" valign="top">
<img src="screenshots/widget-scoreboard.webp" alt="Scoreboard with 7 wins and 3 losses" width="100%">

**Win/Loss Scoreboard**<br>Keep score with a click, a hotkey or a chat command from your mods.
</td>
<td width="33%" valign="top">
<img src="screenshots/widget-giveaway.webp" alt="Giveaway showing the winner" width="100%">

**Giveaway**<br>Viewers join from any platform with a chat command. Draw the winner live.
</td>
<td width="33%" valign="top">
<img src="screenshots/widget-subathon.webp" alt="Subathon timer with five minutes added" width="100%">

**Subathon Timer**<br>Subs, gifts and tips add time to the clock. You set how much each one counts.
</td>
</tr>
</table>

- **More widgets:** goals, viewer count, top supporters, latest follower, Now Playing, counters and live credits
- **Visual Shoutout:** `!so` shows a card with a clip from the creator's channel
- **Media Player:** play your own sounds, images and videos from the Dashboard, a hotkey, a chat command or a reward
- **OBS on a second PC:** overlays and docks load over your home network

Scene themes, chat styles and Companions install with one click from the [free library](https://www.pixelychat.com/themes/). You can also [create your own](https://www.pixelychat.com/themes/create/).

### Audience

**Give chat a part in the show.** Viewers from every platform play together, at the same time.

<table>
<tr>
<td colspan="2" valign="top">
<img src="screenshots/platform-race.webp" alt="A Platform Race between Twitch, YouTube, TikTok and Kick, won by YouTube" width="100%">

**Platform Race**<br>Twitch against YouTube against Kick against TikTok. Every message moves your platform's boat, and gifts give it a boost.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/games-boss.webp" alt="Viewers fighting a boss on stream" width="100%">

**Boss Fight**<br>Chat teams up to take down a boss. It can even be you.
</td>
<td width="50%" valign="top">
<img src="screenshots/games-trapdoor.webp" alt="Viewers standing on three trapdoors" width="100%">

**Trapdoor**<br>Three doors, one bad choice. Last viewer standing wins.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/rewards.webp" alt="A reward with its price on Twitch, Kick and TikTok, next to the reaction it plays" width="100%">

**Rewards**<br>Twitch and Kick viewers spend points, TikTok viewers send a gift. All of them set off the same video, sound, spoken line or camera effect.
</td>
<td width="50%" valign="top">
<img src="screenshots/brb-screen.webp" alt="Be Right Back screen with a game of Word Mix" width="100%">

**BRB screens**<br>Let chat play Word Mix, or show your clips, while you grab a drink.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="screenshots/spin-wheel.webp" alt="Spin wheel with challenges for the streamer" width="100%">

**Spin wheel, polls and queues**<br>Let the wheel decide, ask chat what to play next, or line viewers up for a match.
</td>
<td width="50%" valign="top">
<img src="screenshots/song-requests.webp" alt="Song request queue on stream, with a request from chat" width="100%">

**Song requests**<br>Viewers request songs in chat or with Channel Points, and the queue shows on stream.
</td>
</tr>
</table>

- **More games:** Word Mix, Duels and Trivia, with statistics and leaderboards
- **Start a game** from the Dashboard, a chat command or a reward
- **Refunds:** give Channel Points back on Twitch and Kick right from PixelyChat

### Dashboard

**Your whole stream on one screen.** Every stream control sits right next to your chat, along with viewers and support.

<table>
<tr>
<td width="33%" valign="top">
<img src="screenshots/dashboard-controls.webp" alt="Dashboard buttons with a running poll and giveaway" width="100%">

**Controls within reach**<br>Start a poll, go BRB, draw a winner or raid out with one click.
</td>
<td width="33%" valign="top">
<img src="screenshots/earnings.webp" alt="Estimated earnings per platform" width="100%">

**Earnings, live**<br>See roughly what each platform brought in. Only you can see it.
</td>
<td width="33%" valign="top">
<img src="screenshots/stream-recap.webp" alt="Three Stream Recap photos" width="100%">

**Stream Recap**<br>When the stream ends, save a photo of its highlights and share it.
</td>
</tr>
</table>

- **Raid Out:** see which of your favorites and followed Twitch channels are live, pick one and raid
- **Title and category:** change them without opening another tab

### Sidekicks

**A little help behind the scenes.** AI is included with the app. No API key needed.

<table>
<tr>
<td width="50%" valign="top">
<img src="screenshots/companion.webp" alt="Rory the cat, a Companion, saying: Coffee break? Never." width="100%">

**A Companion that talks back**<br>Your AI co-host reacts to chat and stream events, and answers out loud when you talk to it. Pick an avatar or create your own.
</td>
<td width="50%" valign="top">
<img src="screenshots/bot.webp" alt="The bot answering an 8ball question and a mention in chat" width="100%">

**A bot with personality**<br>Commands like `!so` and `!8ball`, plus your own. Viewers can @mention it, and it answers in a personality you pick.
</td>
</tr>
</table>

- **Automatic replies:** greetings, shoutouts, raid replies and timed messages
- **Bot moderation:** block spam and your own list of banned words

### Pilot

**Your phone runs the show.** Pilot turns the phone or tablet you already own into a stream controller.

<img src="screenshots/pilot.webp" alt="Pilot on a phone: chat, stream actions and Companion" width="100%">

Read chat and moderate, start polls, giveaways and timers, change your title and category, control OBS and talk to your Companion. It works in your phone's browser, on the same Wi-Fi as your computer. [Meet Pilot →](https://www.pixelychat.com/news/pilot.html)

### Integrations

**Plays well with your setup.** Keep the tools you already use. PixelyChat connects to them.

| | |
|---|---|
| **OBS** | Overlays, scenes, camera and mic |
| **Streamlabs** | Overlays and tip alerts |
| **StreamElements** | Tip alerts |
| **Ko-fi** | Donation alerts |
| **Stream Deck** | Countdowns, BRB and more at a key press |
| **Streamer.bot** | Actions from chat and events |
| **Discord** | Go-live posts in your channels |

## FAQ

<details>
<summary><b>Is it really free?</b></summary>
<br>
Yes. No licenses, subscriptions or paid tiers hiding the core features. PixelyChat is supported by <a href="https://streamelements.com/pixieontv/tip">donations</a> and <a href="https://www.pixelychat.com/sponsors.html">sponsors</a>. There may be optional paid extras down the line for people who want to support development further, but everything the app does today stays free.
</details>

<details>
<summary><b>Does it work with OBS and Streamlabs?</b></summary>
<br>
Yes. PixelyChat runs a small local web server on your computer. Add a Browser Source, paste the URL it gives you, done. With OBS Studio you can also connect PixelyChat under Setup → Integrations and add the overlays in one click.
</details>

<details>
<summary><b>Is it safe to log in with YouTube or Google?</b></summary>
<br>
It uses the official Google OAuth flow, so you sign in on Google's own page and PixelyChat never sees your password.
</details>

<details>
<summary><b>Does PixelyChat collect or sell my data?</b></summary>
<br>
We do not sell your data. PixelyChat runs mainly on your computer, while our relay handles logins, some optional features and pseudonymous usage statistics. Online services you turn on receive the data they need. The <a href="https://www.pixelychat.com/privacy">Privacy Policy</a> lists what is sent and stored.
</details>

<details>
<summary><b>Will it moderate my chat?</b></summary>
<br>
You can delete messages and block or time out users right from the unified chat, and the bot can remove spam and banned words. It also works alongside bots like Nightbot or StreamElements.
</details>

<details>
<summary><b>What languages does PixelyChat support?</b></summary>
<br>
The app, bot replies, on-screen alerts and spoken announcements are available in 15 languages: English, Arabic, Chinese (Simplified and Traditional), French, German, Indonesian, Italian, Japanese, Korean, Polish, Portuguese (Brazil), Russian, Spanish and Ukrainian.
</details>

## Support & community

| | |
|---|---|
| **Support & bug reports** | [support@pixelychat.com](mailto:support@pixelychat.com) |
| **Discord community** | [discord.gg/NjC9cUgdfQ](https://discord.gg/NjC9cUgdfQ) |
| **YouTube** | [youtube.com/@pixelychat](https://www.youtube.com/@pixelychat) |
| **Support development** | [Donate](https://streamelements.com/pixieontv/tip) |
| **Become a sponsor** | [pixelychat.com/sponsors](https://www.pixelychat.com/sponsors.html) · [sponsors@pixelychat.com](mailto:sponsors@pixelychat.com) |

<div align="center">

<sub>Not affiliated with Twitch, YouTube, Kick, TikTok or Elgato. Elgato and Stream Deck are trademarks of Corsair Memory, Inc.</sub>

</div>
