# Monet

Monet shows the usage limits of every Claude account you use, all at once: in the menu bar of a Mac, and beside the
clock of a Windows PC.

This repository holds **only Monet's releases**: for the Mac, the notarized disk image of each version and the signed
update feed (`appcast.xml`) that Monet checks every hour; for Windows, the installers and their updates. Monet's
source code is private.

You need a Mac with macOS 15.4 (Sequoia) or later, and one or more Claude accounts on a paid plan (Pro, Max or Team).
For a PC, read [Monet for Windows](#monet-for-windows); everything else on this page is about the Mac.

## Install

1. Download `Monet-<version>.dmg` from the latest release. Its SHA-256 checksum is next to it:
   `shasum -a 256 -c Monet-<version>.dmg.sha256`.
2. Open it and drag Monet to Applications.
3. Open Monet. macOS asks once whether to open an app downloaded from the internet, and names the developer.
   Monet is notarized by Apple.

A small window, **Welcome to Monet**, walks you through its steps:

1. **Continue.**
2. **Know before a limit runs out.** Choose **Allow Notifications** so Monet can tell you when an account is running
   low and when its limit resets, or **Not Now**. You can change this later in System Settings › Notifications.
   If you have installed Monet before, macOS already has your answer and this step is skipped.
3. **Add your accounts.** See the next section. **Done** works once at least one account is added.

Monet then lives in the menu bar: a small sun over water, with one reflection stroke for each account. Each stroke
is as long as that account's limit has left. Click it to see every account.

If the menu bar is full, macOS may hide Monet behind the camera notch, and Monet says so. Hold ⌘ and drag Monet's
icon to the right, or remove an icon you don't use.

To have Monet open when you log in, turn on **Settings › Menu Bar › Open at login**.

## Monet for Windows

Monet for Windows is the same panel, beside the clock of your PC, with the same alerts as Windows notifications. Since 1.0
it does what Monet does on a Mac, apart from [a few things Windows has no place for](#not-on-windows). It signs in to your
Claude accounts itself, or it shows the accounts of the Monet on your Mac or on another PC.

**You need** Windows 11 (22H2 or later). To show another computer's accounts you also need Monet on that computer (1.13.2
or later on a Mac, 1.0 or later on a PC), and [Tailscale](https://tailscale.com/download) on both, signed in to the same
Tailscale account. That is how they reach each other; Monet opens nothing to the internet.

**Install it**

1. On the PC, open [the Windows release](https://github.com/Pr0gu/Monet-releases/releases/tag/win) and download the
   installer:
   - **`Pr0gu.Monet-win-x64-Setup.exe`** for most PCs;
   - **`Pr0gu.Monet-win-arm64-Setup.exe`** for a PC with an ARM processor. Windows says which yours is in Settings ›
     System › About, at **System type**.
2. Run it. It installs for you alone and doesn't ask for an administrator.
   - The installer isn't signed, so Windows doesn't know the publisher. If it says **Windows protected your PC**,
     choose **More info**, then **Run anyway**. If your browser holds the file back, choose to keep it.
   - If it says that **Smart App Control** blocked it, there is no such button: while that is on, Windows runs no
     unsigned app at all and makes no exception for one. Monet runs there only once it is off, in Windows Security › App &
     browser control. It protects the whole PC, so weigh that first. An up-to-date Windows 11 lets you turn it on again.

**Sign in on the PC**

1. Monet opens **Settings › Accounts** by itself. Press **Add account**.
2. Anthropic's **Log in** page opens in your default browser. Log in with the account you want to add, then click
   **Authorize**. You type your password there, never in Monet.
3. Monet says the account is connected, and you can give it a name. Press **Add another** for the next one, or **Done**.

Your browser signs Monet in to the Claude account it is signed in to. For a different one, sign out of claude.ai in your
browser first. A sign-in lasts about four weeks. Monet reminds you three days before one ends, and **Sign in again** is in
the account's menu at any time.

**Or show your Mac's accounts**

1. On the Mac, open **Settings › Devices** and turn on **Share with your devices**. Type a name for the PC and press
   **Add Device**. Monet shows an address and a code, once.
2. On the PC, open **Settings › Devices**, type the address and the code, and press **Show its accounts**.

The PC then shows, and the Mac decides. It asks your Mac about once a minute while the Mac is awake, and says so when it
can't reach it. Names, order and alert levels are changed on the Mac. What the tray icon shows, quiet hours, and lines you
hide on a card are the PC's own. Accounts you signed in to on the PC itself rest meanwhile, and are back when you press
**Stop showing them**.

Either way your accounts are in the panel: click Monet's icon beside the clock. Windows puts a new icon behind the arrow
there; to keep it in sight, turn Monet on in Windows' Settings › Personalization › Taskbar › Other system tray icons.

**Settings › Tray icon** has the rest of the icon's choices: a number in place of the sun, and which account it follows;
**Show each account separately**, an icon for every account; **Open the panel with**, a shortcut that works in any app; and
**Keep the panel open** when you click elsewhere.

**See what you used, and what it would have cost (1.0)**

Right-click Monet's icon and choose **Details**.

- **Usage & spend** is what your Claude Code work would have cost at API prices: by day or hour, by account, model and
  project, beside what your plans cost. Monet counts it from Claude Code's own logs on the PC. The logs don't say which
  account did the work. For that, press **Set up** at Settings › Data › **Cost tracking**: Monet shows the five lines it
  would add to Claude Code's settings first, and **Turn off** takes them out again.
- **Each account** has its 5-hour and weekly use over 24 hours, 7 days or 30 days, its pace, its bill, and a report of every
  finished week.
- **Export CSV…** saves the numbers as a file a spreadsheet opens.

**Show the PC's accounts on your other computers and your iPhone (1.0)**

In **Settings › Devices** on the PC, turn on **Share with your devices**, give the other device a name and press **Add
device**. Type the address and the code it shows into Monet on a Mac or another PC, or scan the picture with the iPhone app.
They show your accounts and sign in to nothing. A computer can also use the PC's subscriptions, once you turn on **Share
subscriptions** in its row.

**Use your subscriptions with Claude Code on the PC (0.11)**

If you have more than one Claude subscription, Claude Code's chats can run on whichever one you choose, and change to
another while they are open.

1. Open **Settings › Accounts › Claude Code**. Monet shows the exact lines it would add: to the settings of VS Code and of
   each editor built on it that you have, to Claude Code's settings, and to your PATH for terminals. Press **Turn on**. It
   keeps a copy of each file first, and **Turn off** puts every one back.
2. Get your subscriptions onto the PC:
   - **From your Mac,** with no sign-in on the PC: in the Mac's **Settings › Devices**, turn on **Share subscriptions** for
     the PC. The PC then opens this page by itself and offers them; press **Use them**. One you add, renew or remove on
     the Mac changes on the PC too.
   - **On the PC:** press **Add subscription**, choose a name such as "work", and sign in through Claude Code in the
     terminal window that opens.
3. Choose what **New chats start on**.

**To move a chat that is open,** click its account in the panel and choose where it goes under **Move to**, or type
`sub <name>` in the chat. `sub all <name>` moves every chat, and `sub who` shows which chat runs on which subscription. A
busy chat finishes first. Your next message then carries on the same conversation on the other subscription. A chat in a
terminal can't change while it runs: it takes the new one when you start it again.

**Switch chats automatically at a limit,** on the same page, does that by itself when an account runs out.

Sessions that Claude Code starts by itself in the background run on your normal login on a PC, because there it starts them
without Monet.

**In a terminal (1.0).** Turn on **monet in a terminal** in Settings › Data. A new terminal then knows `monet usage` (each
account's limits), `monet cost`, `monet guard --min 20` (tells a script whether any account has 20 % left) and `monet
statusline`, which puts your accounts' room under every Claude Code chat. Settings › Data has the lines for that.

**In Draumo's top bar (1.0).** Settings › Draumo › **Connect to Draumo**, as on a Mac.

**Updates.** Monet looks for a new version every hour and downloads it quietly; the panel then reads **Restart to
update**. It takes only a version signed with Monet's own key. To stop that, turn off **Settings › About › Update
automatically**.

**To remove it:** Windows' Settings › Apps › Installed apps › Monet › **Uninstall**. That takes its settings, its
sign-ins, its history and the code of your Mac with it, puts Claude Code's settings and your PATH back, and takes its card out of
Draumo. If it showed another computer's accounts, remove the PC there too, in **Settings › Devices**.

**Privacy on the PC.** For accounts you signed in to on the PC, Monet contacts Anthropic: platform.claude.com for the
sign-in, api.anthropic.com for usage and your plan, and status.claude.com for Claude's status. It contacts github.com
(this repository) for updates; the computer whose accounts it shows, over Tailscale; and api.draumo.com, only once you
connect it to Draumo. Nothing else, and no analytics.

- **A sign-in stays on that PC,** in Windows' Credential Manager. It lets Monet read who the account is and how much it has
  used. It can't run Claude. Monet never reads Claude Code's own sign-in.
- **What your Mac sends** is what its panel shows: names, plans, usage, reset times and the settings the PC follows. Never a
  sign-in or an email address. The code it was paired with is in Credential Manager too.
- **A subscription for Claude Code** is a token of its own, kept in Credential Manager. Monet hands it to the chat it starts
  and to nothing else. Your Mac sends the PC its subscriptions only after you turn on **Share subscriptions** there, sealed
  for that PC alone, and they leave the PC when you stop using them or stop showing the Mac's accounts.
- **What it reads for the cost:** from Claude Code's own logs on the PC only the models, the token counts, the times and the
  project folders' names. What you and Claude wrote is never read into Monet. A PC that shows another computer's accounts sends
  that computer these totals.
- **What Draumo gets** is what the panel shows: each account's name, its use and its reset times. Never an email Monet keeps, a
  plan, a cost or a token.
- **What a paired device gets** is encrypted for it alone: names, colours, plans, usage and renewals. Never a sign-in or an
  email.
- Monet's settings, your accounts' names and emails, their numbers and their history are in `%LOCALAPPDATA%\Monet`.

### Not on Windows

- **Widgets.** Windows 11 takes a widget only from a signed app, and Monet for Windows isn't signed.
- **Text beside the icon:** names, bars, or a percentage beside the sun. Windows gives a tray icon no room for text. Rest the
  pointer on the icon, and its tooltip says it in words.
- **Shortcuts and iCloud,** which are Apple's. `monet` gives your scripts the same answers, and a PC that shows another
  computer's accounts takes their names, colours and alert levels from there.
- **Moving over from `~/.claude/sub`,** a tool that only exists on a Mac.

## Add your accounts

Each account signs in once, on Anthropic's own sign-in page. You type your password there, never in Monet, and
Monet never sees it.

1. In Monet, click **Add Account**. It is in the first-run window, in **Settings › Accounts** (**+ Add Account**),
   and in the menu bar panel before any account is added.
2. Anthropic's **Log in** page opens in your default browser, where your saved passwords are. Log in with the
   account you want to add (by email, Google or Apple), then click **Authorize**.
3. Monet says the account is connected, under its Claude name (for example **"Jane Doe is connected"**), or under
   the name your other Macs give it, and you can rename it there, to "Work" for instance. If your other Macs keep it
   hidden, Monet says so and offers **Unhide**.
4. Click **Add Another** for the next account, or **Done**.

Your browser signs Monet in to the Claude account it is signed in to. To add a different account, sign out of
claude.ai in your browser first, then click **Add Another**.

If you add an account that is already in Monet, its sign-in is renewed, and Monet says so (**"Jane Doe is signed in
again"**). While Monet waits, **Cancel** stops the sign-in; if nothing comes back within 10 minutes, Monet says so and
saves nothing, and **Try Again** starts over. If an account's access ever expires, its row says so and offers **Sign
in**.

**Sign in again before it ends.** Each account's sign-in in Monet lasts about four weeks. In its last week Settings ›
Accounts says when it ends and offers **Sign In Again…**, the account's row says **sign-in ends Thu** where it has room
(not while Monet is waiting for Anthropic or can't reach it), and three days before the end a notification offers
**Sign In Again**. You can sign in again at any time from the account's menu in the panel or in
Settings. Monet asks you to sign in as that account. If your browser signs in as a different one, Monet tells you and
adds nothing.

**To remove an account:** Settings › Accounts, select it, then **− Remove**. This deletes its sign-in and its
history on this Mac. Your Claude account itself is not changed.

## Your accounts on another Mac (1.6)

A second Mac can show the first one's accounts and sign in to none of them. Both need Monet, and
[Tailscale](https://tailscale.com/download) signed in to the same Tailscale account.

1. **On the Mac with your accounts:** in **Settings › Devices**, turn on **Share with your devices**, type a name for the
   other Mac and press **Add Device**. Monet shows an address and a code, once.
2. **On the other Mac:** in **Settings › Devices**, under **Show another computer's accounts**, type both in and press
   **Show Its Accounts**. Monet starts again and shows them. **Stop Showing Them**, on the same page, ends it.

It asks the first Mac about once a minute while both are awake, and says so when it can't reach it. Accounts, names,
plans and alert levels are changed on the first Mac.

**The first Mac sends the alerts.** To get them on the other one as well, turn on **Alert on this Mac too** in its
Settings › Alerts (1.13.8). They go by the first Mac's levels.

## Use your Claude subscriptions with Claude Code (1.10)

If you have more than one Claude subscription, Claude Code chats can start on whichever one you choose.

1. **Add a subscription.** In **Settings › Accounts**, open an account's **sub slot** menu and choose **Add
   Subscription…**. Name it, then click **Open Terminal**. Terminal runs `claude setup-token`; approve in your
   browser, signed in as that account. The window says when Monet has added it, then closes by itself (the first
   time, macOS may ask whether Terminal may close it).
   - The token goes into your login Keychain in that window, through macOS's own `security` tool. It never passes
     through Monet, and the window shows "(token received)" instead of it.
   - **Remove “name”…** in the same menu deletes it.
2. **Turn it on.** The first time Monet 1.10 opens on a Mac with Claude Code, it offers **Use subscriptions with
   Claude Code**. The same switch is in Settings › Accounts. Before anything changes, it shows the exact lines it
   adds (see Privacy).
3. **Choose.** New chats start on the subscription you pick with `sub new <name>` in Terminal (`sub default` goes
   back to your normal login). Chats that are open keep running as they are, and a reopened chat comes back on the
   subscription it started on. If anything goes wrong, a chat starts on your normal login.

`sub` lists them all, and `sub check` checks each one without using it.

**Switch a chat that is already running (1.11).**

- **One chat:** type `sub <name>` inside it. A busy chat finishes first. Monet waits until its reply, command,
  background task or agent is done, never cutting one off. Then it ends the chat's process, and your next message
  resumes the same conversation on the new subscription.
- **A Terminal chat** can't change account while it runs: `sub` gives you the two steps (`/exit`, then
  `claude --resume <id>`).
- **Every chat:** `sub all <name>`. Chats closed or stopped in the last 2 days move at their next message, and new
  chats start there too.
- **In the panel**, each account's card lists the chats running on it, with **Move to…**, and **Switch Chats to “…”**
  moves them all.
- `sub who` shows which chat runs on which subscription. Monet makes the switch, so it has to be running; if it isn't,
  the switch waits until you open it.

**Switch automatically when an account runs out (1.12).** Turn on **Switch chats automatically at a limit** in
Settings › Accounts (or type `sub auto on`). When a chat stops on a limit, or Monet's numbers say its account is out,
that account's chats and new chats move to the account with the most room: a VS Code chat once it has finished, a
Terminal chat at its next start. An account needs at least 10 % left to take chats, and chats don't go back to one
they left for 30 minutes. One notification says where they went; `sub auto` and `sub log` list each decision.

**Move over from `sub`, and back (1.12).** If `~/.claude/sub` runs your chats today:

1. Turn on **Use subscriptions with Claude Code** (the window 1.12 shows at its first launch, Settings › Accounts, or
   **Switch Chats to “…”** in an account's right-click menu). It shows what comes across and each file's exact change,
   with the line of `sub`'s it replaces.
2. Press **Turn On**. One Terminal window copies each token from `sub`'s Keychain item to Monet's; Monet never sees
   them. Then the pins, the new-chat slot, the automatic switch and the limits in force come across, and the files move
   over to Monet's launcher. A VS Code chat stopped at a limit moves when you press **Switch Chats to “…”**.
3. **Turn Off** puts every file back, and `sub` runs your chats again. Nothing of `sub`'s is ever changed.

**Share them with your other Macs (1.13).** Add each subscription once, on the Mac that reads your accounts, and
share them with a Mac you paired in Settings › Devices.

1. **On the first Mac:** Settings › Devices, the other Mac's row, **Share subscriptions**. Monet asks first and says
   what goes where. The switch is off for every device until you turn it on, and a phone never has it.
2. **On the other Mac:** a window says "… shares 2 subscriptions with this Mac". Press **Use Them**. Settings ›
   Accounts then lists each on its account, marked "From …", and offers **Use subscriptions with Claude Code** as on
   any Mac.
3. **They follow.** One you add, renew or remove on the first Mac changes on the other at its next contact, about
   once a minute while both are awake.

To stop: **Stop Using Shared Subscriptions** on the other Mac, the switch off on the first, or **Remove Device**.
Each takes them out of that Mac's Keychain. A subscription you add on the other Mac itself stays that Mac's own.

On a Mac that shows another computer's accounts, **Switch chats automatically at a limit** goes by that one's numbers
while they are fresh (heard from in the last 15 minutes). When it is asleep, only a chat that stops on its own
limit moves.

**More editors, and fish (1.13).** Turn On covers each editor on the Mac that runs the Claude Code extension (VS
Code, VS Code Insiders, Cursor, Windsurf, Devin Desktop, VSCodium, Kiro, Antigravity IDE), each shown as its own
change, and fish as well as zsh and bash. An editor that isn't on the Mac is never written to.

**Already on? (1.13)** Monet never adds to your files by itself. When there is more it could change (another editor
opened, Claude Code installed, a starting mode chosen), Settings › Accounts says **1 change waiting**, shows the
exact lines, and writes them only on **Make Changes**.

**`sub` says whether it worked (1.13).** A command that moves a chat or new chats ends with `sub: ok — …` or
`sub: FAILED — …`. **Copy Instructions for Claude** in Settings › Accounts copies a short block for your
`CLAUDE.md`, so chats on that Mac know how to run it.

## Updates

Monet checks this repository for a new version every hour and downloads one quietly. The update item in the panel's
footer and in the menu-bar icon's right-click menu then reads **Restart to Update**; until you choose it, the update
installs the next time Monet quits. To check now, choose **Check for Updates…** in either place, or in Settings ›
About. To stop the hourly check, turn off **Settings › About › Update automatically**.

Every update is signed, and Monet checks the signature before it installs anything. Since 1.13 it also takes only an
update feed that names Monet itself, so a signed feed made for another build is refused.

## Privacy

**What Monet contacts, and why.** Nothing else, and no analytics or crash reports:

| Where | Why |
| --- | --- |
| claude.com, in your browser | Anthropic's sign-in page, when you add an account |
| platform.claude.com | to finish a sign-in, and to renew an account's access when it expires |
| api.anthropic.com | to read each account's usage limits, and its name and email when it is added |
| status.claude.com | Claude's service status, every 5 minutes, to show incidents |
| github.com (this repository) | the hourly update check, and the download of a new version |
| the computers and the iPhone you pair, over Tailscale | only once you pair one in Settings › Devices. Sent sealed for that device alone: names, colours, plans, usage, renewals and alert levels, never a sign-in or an email. A Mac that shows another computer's accounts sends that one its Claude Code totals. Your subscriptions go to a computer only after you turn on Share subscriptions for it |
| iCloud (Apple), through macOS | to keep Monet's settings the same on your Macs signed in to the same iCloud: account names, colours, alert levels and plans. Never a sign-in, a token or usage |
| app.draumo.com, in your browser | Draumo's page where you allow Monet and choose where its card shows, when you press Connect to Draumo (1.9) |
| api.draumo.com, only once you connect Monet to Draumo | your card in your own Draumo's top bar. Opt-in, off by default, per Mac. Monet can post and update its own card in your top bar; it can't read anything in Draumo or see anyone else's cards. Sent (since 1.9.1 the card mirrors your desktop): what your menu bar shows, for the chip; and for each account your panel shows, its name as the panel shows it, its 5-hour and week use and reset times. An email inside an account's name is masked while Hide emails is on; hidden accounts aren't sent. Never sent: the email Monet keeps for each account, account ids, org names, plans, bills, tokens, project names, costs. Disconnect ends Monet's access, and Draumo takes the card down. A connection lasts a year: Settings › Draumo says until when, Monet reminds you a week before (Connect Again is one click), and tells you once if Draumo ends it. "Use a key instead" takes an API key with `statusItems:write` only; Test checks it with a dry run that stores nothing. Monet never reads your Draumo cards |

Monet asks Anthropic only for permission to read your profile and usage (`user:profile`). It identifies itself
honestly, as `Monet/<version>`.

**What it keeps on your Mac.** Each account's sign-in, and Monet's Draumo token (or your key) if you connect, are kept in your macOS
Keychain, in Monet's own items. The account list and
usage history are in `~/Library/Application Support/Monet/`. Nothing leaves your Mac except the requests above.

**Cost.** Monet adds up what your Claude Code use would cost at API prices, from Claude Code's own logs on this Mac
(`~/.claude/projects`). From those logs it reads only the model and the token counts; what you and Claude wrote is
never read into Monet. Cost per account is optional: **Settings › Data › Cost tracking › Set Up…** shows the five
lines it would add to Claude Code's settings before it changes anything. After that, Claude Code reports each session's cost to
Monet on your own Mac (`127.0.0.1`), and **Turn Off…** removes the lines again.

**Claude subscriptions (1.10).** Monet changes your files only when you choose **Turn On**, after showing you the exact
lines, and it keeps a copy of each file first:

- your editor's settings: `claudeCode.claudeProcessWrapper`, and `claudeCode.initialPermissionMode` when Claude
  Code's settings name a starting mode (the editor would otherwise start new chats in Manual). Since 1.13 that is
  each editor on the Mac that runs the Claude Code extension, each shown as its own change;
- `~/.claude/settings.json`: `CLAUDE_CODE_PROCESS_WRAPPER`, and a start hook that remembers each chat's subscription;
- your Terminal's start-up file (`~/.zshrc`, or bash's): one marked block that puts Monet's `claude` and `sub` first
  on your `PATH`. For fish (1.13), a file of Monet's own instead, `conf.d/monet.fish`.

**Turn Off** in Settings › Accounts puts each file back: byte for byte if you haven't edited it since, otherwise
only Monet's lines go. While it is on, Monet never adds to those files by itself: more changes wait for **Make
Changes** (1.13).

- Monet's launcher lives in `~/Library/Application Support/Monet/bin/`, and Monet refreshes it at each launch. For
  each chat it starts it sets the subscription's token, a tag for cost per subscription, and (since 1.12.1)
  `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG`, so Claude Code doesn't stop a chat you moved to another subscription to ask
  whether to continue. If you set that variable yourself, yours is kept. Claude Code itself keeps the token from the
  chat's commands, hooks and MCP servers. (Up to 1.13.2 Monet also set `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`, which made
  every chat start in Manual.)
- Each subscription's token is a login-Keychain item that trusts Monet and macOS's `security` tool, so chats start
  without a prompt. Any program running as you can read it the same way.
- **Shared subscriptions (1.13)** go only to a computer you turned **Share subscriptions** on for, over the paired
  link between your own Macs on Tailscale, sealed with that device's own key: never to a phone, never through
  iCloud, never into a log. The other Mac keeps them in its login Keychain like its own, and **Stop Using Shared
  Subscriptions** there, the switch off, or **Remove Device** takes them out again.
- **Switching a chat (1.11)** reads Claude Code's list of open chats on this Mac, and macOS's own process records. For
  a chat you asked to switch, it also reads the end of the conversation's file, to tell whether the reply has
  finished. It never reads a chat's environment, where its token is. Once that chat has finished, Monet sends its
  process one interrupt, as Ctrl-C would. Nothing else.

**What Monet never touches.** Monet never reads or changes Claude Code's own sign-in, so it can't sign you out of
Claude Code. It never sees your password.

## Releases

- `v<version>`: Monet for the Mac. The newest one is marked **Latest**, and its `appcast.xml` is Monet's update feed.
- `win`: Monet for Windows. Always the newest: the two installers, and the updates an installed Monet reads.
- `dev`: a pre-release test channel that only Monet Dev reads. Monet Dev is the developer's own test build, so
  this channel is not for installing.

Monet is an independent app. It is not made by, or affiliated with, Anthropic.
