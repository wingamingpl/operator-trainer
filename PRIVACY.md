# TAC-OS Privacy Policy

Last updated: 1 January 2027. Applies to TAC-OS Operator Trainer 2.0.0 and newer.

TAC-OS ("the mod") is a free, unofficial mod for OPERATOR. It is made by one person, WindowsExpert ("I", "me"), who decides what data the mod sends and why. The mod is not made or endorsed by Vector Interactive.

## Short version

- The mod has no accounts, no ads and no tracking for advertising. I don't sell data.
- **Performance stats** are on by default. You can turn them off in **Settings > Help & Bugs > Send Performance Stats**.
- From version 2.1.0, **Settings > Security & Privacy > What the Mod Sends** has a switch for each thing the mod may send, a counter of what was sent, and **Delete My Reports**. **Offline Session** sends nothing until the next start, and **Ask Before Sending** makes the mod ask you first.
- **Bug reports**, **votes**, **ratings** and **typed answers** are only sent when you press the button.
- The mod doesn't add your name, email, Steam name or Steam ID to anything it sends to me.
- Like every internet connection, a request shows your IP address to the server that receives it. Below you can read what happens to it.

## What the mod sends to me

### Performance stats (on by default)

While the game is running, the mod sends one report every 15 minutes, if you spent at least one minute of that time in a map. Before the first report, the mod shows a message that stats are on and where to turn them off.

A report has:

- average FPS, lowest FPS, seconds measured and seconds under 30 FPS
- the map, and whether you were the host or a client
- mod version and edition, mod loader and game version
- which mod options are on
- graphics card, processor, amount of memory and screen size. From version 2.1.0 you can leave these out with **PC Parts in Stats**
- a random id. It is new every time the game starts. You can also make a new one with **New Stats ID**

**Why:** to find options that slow the game down, and to see which maps, options and versions are used most.

### Bug reports (only when you send one)

A report is sent when you press **Send Bug Report**, or when you use Ctrl+B to report an option as broken. You can switch both off with **Allow Bug Reports**.

A report has:

- mod version, build date and edition, mod loader, game version and Unity version
- the map, whether you were the host or a client, and how many minutes the game was running
- menu theme and language
- which mod options are on, and the option you reported, if you reported one
- the last 60 lines of the mod loader's log. From version 2.1.0 you can leave the log out with **Put the Log in Reports**
- from version 2.1.0, the text you typed in **Your Words**, if you typed any
- from version 2.1.0, a random code. Only your PC and my server have it, and it is used to delete the report when you ask

From version 2.1.0 you can also leave the options out with **Options in Reports & Stats** (this counts for stats too), and read the whole report first in **Settings > Security & Privacy > Report Preview**.

Before sending, the mod removes your Windows user name, PC name, user folder, Steam IDs and IP addresses from the log lines, and from version 2.1.0 also your Steam name. It cleans the text you typed in the same way. **The log is also written to by the mod loader and by your other mods.** They could write something personal that the mod doesn't recognise, such as a player name. If you're not sure, read the log first (**Settings > Copy Log to Desktop**), or post on the Nexus Bugs tab instead.

**Why:** to find and fix bugs.

### Tester activity (only in preview versions)

Preview versions only work for testers on my list. From 2.1.0 Preview 3, a preview sends this about 1 minute after the game starts, and then every 5 minutes:

- your tester code. It is made from your Steam ID and is the same code that is on the tester list, so **I know that it is you**
- mod version, map, how long you played on it, and whether the game was just started
- which mod options are on, unless you switched off **Options in Reports & Stats**
- how many items of the Test Checklist you ticked

The preview shows a message about this the first time. You can switch it off with **Send Tester Activity** in **Settings > Security & Privacy > What the Mod Sends**. Normal versions never send this. It is kept apart from the performance stats, which stay anonymous.

**Why:** to see which testers are active and what still needs testing.

### Votes and ratings (only when you send one)

These have the mod version, the question and your answer or answers. From version 2.0.5 a poll can also open as a small window when a map loads. Nothing is sent until you press **Vote** in it, and **Dismiss** closes it without sending anything. From version 2.1.0 you can switch votes, ratings and this window off with **Votes & Ratings**.

**Why:** to decide what to work on next.

### Typed answers (only when you send one)

From version 2.1.5 I can ask a question that you answer in your own words. It can open as a small window when a map loads, and it is also in **News > Community Board**. An answer has the mod version, the question and the text you typed, up to 300 characters.

Nothing is sent until you press **Send** or Enter after you typed something, and **Dismiss** closes the window without sending anything. Before sending, the mod cleans the text in the same way as the text in a bug report. It can't recognise everything, so **don't write your name or anything private in an answer**. You can switch questions off with **Votes & Ratings**.

**Why:** to hear what players think and decide what to work on next.

## Your IP address

Reports go to a small server program I run on Cloudflare. It uses your IP address only to stop spam and fake reports:

| Sent | What is kept | How long |
|---|---|---|
| Bug report | your IP address | 5 minutes |
| Performance stats | a shortened hash (scrambled code) made from your IP address and the date | up to about 3 days |
| Vote, rating or typed answer | the same kind of hash | about 24 hours |

Your IP address and the hash are not passed on to Discord. I don't use them to find out who you are.

The server also counts how many reports it refused each day, for example because they were broken or too many. These are only numbers, without IP addresses, and are deleted after 90 days.

## Where the data goes and how long it stays

- **Performance stats** are stored in a Cloudflare database for up to about 3 days. Once an hour, a summary and a list of the reports from that hour are posted to a private Discord channel.
- **Tester activity** is stored in the same Cloudflare database with your tester code, and is deleted after 90 days. It is not posted to Discord. Only I can see it, in my own app. **Delete My Reports** doesn't delete it, so write to me if you want it removed sooner.
- **Daily totals** are made from the performance stats, for example how many game sessions there were and how long each map was played. They have no random ids and no IP hashes. Cloudflare keeps them until I delete them, and daily, weekly and monthly summaries are posted to the private Discord channel. The number of bug reports, votes and ratings per day is counted too.
- **Bug reports** are posted to the private Discord channel. They are not stored on Cloudflare. For reports from version 2.1.0 and newer, Cloudflare keeps the random code and the number of the Discord message for 90 days, so the report can be deleted when you ask.
- **Votes** are added to the totals of the poll. Cloudflare keeps only the totals, without IP addresses, until 180 days after the last vote in that poll. The totals are posted to the private Discord channel, and the mod shows them to you after you vote.
- **Ratings** are posted to the private Discord channel. Cloudflare keeps the totals, without IP addresses, until 180 days after the last rating with that number of stars.
- **Typed answers** are stored in the Cloudflare database with the question, the mod version and the day, without your IP address or its hash, and are deleted after 180 days. They are also posted to the private Discord channel. Because they are anonymous, **Delete My Reports** can't find yours. Write to me with the text of the answer if you want it removed.
- **Messages in Discord** stay until I delete them. I delete them when I no longer need them to fix bugs or improve the mod.

Only I, and people who help me develop the mod, can see the Discord channel.

## Other services

These companies handle data under their own privacy policies. Their servers can be outside your country, including in the United States.

- **Cloudflare** receives and stores the reports: https://www.cloudflare.com/privacypolicy/
- **Discord** is where I read them: https://discord.com/privacy
- **GitHub**: when the game starts, and every few minutes after, the mod downloads small text files from GitHub (the oldest version that still works, the list of official builds, news and settings). The mod sends no information about you with this, but GitHub sees your IP address: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement
- **jsDelivr**: from version 2.1.0, the mod downloads the same small text files from jsDelivr when GitHub can't be reached. The mod sends no information about you with this, but jsDelivr sees your IP address: https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net
- **Steam**: the lobby features below use Steam: https://store.steampowered.com/privacy_agreement/
- **Nexus Mods**: links in the menu open the mod's page in your browser: https://help.nexusmods.com/article/20-privacy-policy

## What other players in your lobby can get

Some lobby features share data with the other players through the Steam lobby. Steam can also show it to people who can find the lobby. It is not sent to me.

- the waypoint you place, if **Share My Waypoint** is on (it is on by default)
- if you're the host: your welcome message, host notes, blocked categories and co-op challenge
- if you're the host and move your teammates: the place on the map they are moved to
- if you're the host and use **Only Trusted Friends** (from version 2.1.0): the Steam IDs of the friends on your list
- if you're the host and use **Friend Permissions** (from version 2.1.0): the Steam IDs of those friends who are in the lobby, and what you let them use
- if you're the host and switch on **Show My Options to Friends** (from version 2.1.0, off by default): which mod options you have on
- if you're the host and kick someone with a reason: the reason and that player's Steam ID

## What stays on your PC

The mod saves files in the game folder, in "Operator Trainer" folders in your Documents, Pictures and local app data, and on your desktop when you copy a log or settings code there. They hold your settings, statistics, screenshots, reports and notes. If you use them, the ban list, mute list, whitelist, trusted friends list and player notes also hold the names or Steam IDs of other players. The mod doesn't send these files to me. You can delete them at any time.

From version 2.1.0 the mod also keeps, only on your PC, a count of the reports it sent and how big they were, the random codes of your last 20 bug reports for up to 90 days, and the random ids of your stats for a few days. **Delete My Reports** uses these.

It also keeps, only on your PC, your last 20 starts, who you kicked from your lobbies (name, time and reason), and the list of your other mods and loader files to see changes. **Data on This PC** deletes your records, and **Self-Cleaning History** can delete old ones by itself. **Download Checker** only looks at TAC-OS files in your Downloads folder, when you press the button. Nothing of this is sent to me.

The mod reads your PC name, Windows user name and Windows machine id to make a code that shows its saved version check belongs to this PC. The code can't be turned back into those names. It stays on your PC.

If you copy a log, crash files or a settings code and share it yourself, check it first. These copies can have your user name in them. From version 2.1.0, **Clean Logs** takes names, Steam IDs and IP addresses out of the logs you copy. Crash dumps can't be cleaned. From the same version, settings codes leave out your notes, player names and ban list.

## Testers and blocked players

The settings file on GitHub can have the Steam IDs of testers and of players who are blocked from using the mod, or codes made from those Steam IDs. **That file is public.** I only add a tester's Steam ID after they agree. The mod compares the list with your Steam ID on your own PC. It doesn't send your Steam ID to me. Preview versions send your tester code, see **Tester activity** above.

## Legal reasons for using the data

If the GDPR or a similar law applies to you, my legal reasons are:

- **Bug reports, votes, ratings and typed answers:** your consent, which you give by pressing the button.
- **Tester activity:** my legitimate interest in seeing what was tested. You can object at any time by turning it off.
- **Performance stats:** my legitimate interest in finding performance problems. You can object at any time by turning the stats off.
- **IP address checks and the blocked players list:** my legitimate interest in stopping spam and abuse.

## Your rights

Depending on where you live, you can ask to see, correct or delete your data, ask for a copy, limit or object to its use, and take back your consent. You can also complain to the data protection authority in your country.

From version 2.1.0 you can press **Delete My Reports** in **Settings > Security & Privacy > What the Mod Sends**. It deletes your last 20 bug reports from the last 90 days, and the stats from this PC that are still in the database. It can't take your data out of the daily totals or out of the hourly summaries that were already posted to Discord. Write to me if you want those summaries removed too.

For older versions and older reports: reports don't say who you are, so I usually can't tell which ones are yours. To help me find a bug report, tell me the date, time and time zone, the mod version and the map.

You don't have to send anything. The mod works the same with stats and bug reports off.

## Children

The mod is not meant for children, and I don't knowingly collect their data. If you think a child sent something personal, contact me and I'll delete it.

## Changes

If this policy changes, I'll change the date at the top. If the mod starts to send something new, I'll say so in the changelog before you update.

## Contact

Send a private message to the uploader of the mod on Nexus Mods: https://www.nexusmods.com/operator/mods/263
