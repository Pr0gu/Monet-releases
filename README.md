# Monet

Monet is a macOS menu bar app that shows the usage limits of every Claude account you use, all at once.

This repository holds **only Monet's releases**: the notarized disk image of each version, and the signed update
feed (`appcast.xml`) that Monet checks every hour. Monet's source code is private.

You need a Mac with macOS 15.4 (Sequoia) or later, and one or more Claude accounts on a paid plan (Pro, Max or Team).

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

## Updates

Monet checks this repository for a new version once a day. Every update is signed, and Monet checks the signature
before it installs anything. To check now, choose **Check for Updates…** in the panel's **More** menu. To stop the
daily check, turn off **Settings › About › Check for updates automatically**.

## Privacy

**What Monet contacts, and why.** Nothing else, and no analytics or crash reports:

| Where | Why |
| --- | --- |
| claude.com, in your browser | Anthropic's sign-in page, when you add an account |
| platform.claude.com | to finish a sign-in, and to renew an account's access when it expires |
| api.anthropic.com | to read each account's usage limits, and its name and email when it is added |
| status.claude.com | Claude's service status, every 5 minutes, to show incidents |
| github.com (this repository) | the daily update check, and the download when you install an update |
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

- VS Code's settings: `claudeCode.claudeProcessWrapper`, and `claudeCode.initialPermissionMode` when Claude Code's
  settings name a starting mode (VS Code would otherwise start new chats in Manual);
- `~/.claude/settings.json`: `CLAUDE_CODE_PROCESS_WRAPPER`, and a start hook that remembers each chat's subscription;
- your Terminal's start-up file (`~/.zshrc`, or bash's): one marked block that puts Monet's `claude` and `sub` first
  on your `PATH`.

**Turn Off** in Settings › Accounts puts each file back: byte for byte if you haven't edited it since, otherwise
only Monet's lines go.

- Monet's launcher lives in `~/Library/Application Support/Monet/bin/`, and Monet refreshes it at each launch. For
  each chat it starts it sets the subscription's token, the switch that hides the token from the chat's tools, a tag
  for cost per subscription, and (since 1.12.1) `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG`, so Claude Code doesn't stop a
  chat you moved to another subscription to ask whether to continue. If you set that variable yourself, yours is kept.
- Each subscription's token is a login-Keychain item that trusts Monet and macOS's `security` tool, so chats start
  without a prompt. Any program running as you can read it the same way.
- **Switching a chat (1.11)** reads Claude Code's list of open chats on this Mac, and macOS's own process records. For
  a chat you asked to switch, it also reads the end of the conversation's file, to tell whether the reply has
  finished. It never reads a chat's environment, where its token is. Once that chat has finished, Monet sends its
  process one interrupt, as Ctrl-C would. Nothing else.

**What Monet never touches.** Monet never reads or changes Claude Code's own sign-in, so it can't sign you out of
Claude Code. It never sees your password.

## Releases

- `v<version>`: Monet. The newest one is marked **Latest**, and its `appcast.xml` is Monet's update feed.
- `dev`: a pre-release test channel that only Monet Dev reads. Monet Dev is the developer's own test build, so
  this channel is not for installing.

Monet is an independent app. It is not made by, or affiliated with, Anthropic.
