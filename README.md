# HyzenShell
[![Download HyzenShell](https://img.shields.io/badge/Download-v0.0.4-2ea44f?style=for-the-badge&logo=github)](https://github.com/NikhilBisht2/HyzenShell-Releases/releases/tag/v0.0.4)
<p align="center">
  <img src="./hyzen-lobby.webp" alt="HyzenShell Terminal Interface" width="100%">
</p>
Chat from your terminal on **Windows, Linux or macOS**. Invite a friend with a one-time key, meet someone who shares your interests, or open a room for a group. Sign in with GitHub to use **HyzenDev** for repository channels and shared work notes.

[Download](#download) · [First chat](#first-chat) · [Commands](#commands) · [Report or block](#report-or-block) · [Troubleshooting](#troubleshooting) · [Update or uninstall](#update-or-uninstall)

> **Preview v0.0.4**
>
> TLS protects the connection. HyzenShell does not use end-to-end encryption. The service can read messages, including private chats. Read the [Terms of Use](https://hyzenshell.duckdns.org/terms) and [Privacy Notice](https://hyzenshell.duckdns.org/privacy) before connecting.

## Download

Open **Releases** on this repository and expand **Assets** for the version you want. Download `SHA256SUMS` and **one** client file from the same release. The client is portable and connects to the hosted service by default.

| Platform | Processor | File |
| --- | --- | --- |
| [Windows](#windows) | Intel or AMD x64 | `hyzen-windows-amd64.exe` |
| [Windows](#windows) | ARM64 | `hyzen-windows-arm64.exe` |
| [Linux](#linux) | x86_64 | `hyzen-linux-amd64` |
| [Linux](#linux) | aarch64 or arm64 | `hyzen-linux-arm64` |
| [macOS](#macos) | Apple silicon or Intel | `hyzen-mac.zip` |

On Windows, check **Settings → System → About → System type**. On Linux, run `uname -m`. GitHub's automatic source archives do not contain the client.

### Verify and run

Open a terminal in the download folder. Compare the SHA-256 hash of your download with the entry for its exact filename in `SHA256SUMS`. Letter case does not matter. **Stop if the hashes differ.** The examples for Windows and Linux use x64. On ARM64, substitute the matching filename from the table in each command.

The v0.0.4 Windows builds are unsigned. The Mac build has no Apple Developer ID signature or notarization. If your system blocks a file, check its origin and checksum and follow your device's security policy.

### Windows

In PowerShell, check the file and its expected hash.

```powershell
(Get-FileHash .\hyzen-windows-amd64.exe -Algorithm SHA256).Hash
Select-String -Path .\SHA256SUMS -SimpleMatch 'hyzen-windows-amd64.exe'
```

If they match, launch the client from PowerShell.

```powershell
.\hyzen-windows-amd64.exe
```

### Linux

```sh
sha256sum hyzen-linux-amd64
grep 'hyzen-linux-amd64$' SHA256SUMS
```

If they match, make the file executable and launch it.

```sh
chmod +x hyzen-linux-amd64
./hyzen-linux-amd64
```

### macOS

Verify the ZIP before extracting it.

```sh
shasum -a 256 hyzen-mac.zip
grep 'hyzen-mac\.zip$' SHA256SUMS
```

If they match, extract the universal client and run it in Terminal.

```sh
unzip hyzen-mac.zip -d HyzenShell
./HyzenShell/hyzen-mac
```

## First chat

The lobby opens before you connect. On your first online action, read the terms, scroll to the end if needed, and press **Y** only if you are at least 18 and agree. **Esc** cancels. The client remembers your acceptance for this profile and service.

**To chat with a friend**

1. Both of you choose **4 · Chat with a friend**.
2. Choose **Create an invite** and share the one-time key privately. Keep your client open.
3. Your friend chooses **Use an invite**, pastes the key into the hidden prompt and presses **Enter**.
4. Type a message and press **Enter**. Either person can use `/leave` to end the chat for both.

The first person to redeem the key joins you. If the invite expires or you disconnect, create a new one.

### Explore the lobby

Press a number or use **↑** and **↓** followed by **Enter**.

| Lobby option | What to do |
| --- | --- |
| **1 · Random chat** | Wait for a partner. Press **Esc** to cancel or use `/next` after matching. |
| **2 · Find by interest** | Enter interests such as `hiking, cinema, jazz`. This search only pairs people with a shared interest. |
| **3 · Community rooms** | Create a room, join with a shared key or open a saved room. Use `/share` inside a saved room to reveal its key. |
| **4 · Chat with a friend** | Create or redeem a one-time invitation. |
| **5 · HyzenDev** | Sign in with GitHub to open repository channels and shared notes. |

### HyzenDev

Choose **5** or type `/dev`. On a shared computer, press **R** to turn off **Remember this device** before signing in. Approve only the code you requested on GitHub. On your own device, choose **Continue as** on later visits.

If no repositories appear, open **Connect repositories**, select the repositories you want the HyzenDev GitHub App to access and press **R** back in HyzenDev to refresh. If a teammate invited you, open **Invitations**. In a channel, press **F2** for actions and note tools. Use `/logout` to forget your saved sign-in on this device.

## Commands

Type `/` or press **Ctrl+P** at an empty prompt. Use **↑** and **↓** to choose a command, **Tab** to complete it and **Enter** to run it. **F1** opens help. **Esc** goes back.

| Command | Action |
| --- | --- |
| `/invite` · `/friend` | Open the invitation menu or enter a friend's key privately. |
| `/random` · `/topic` | Start a random search or choose interests. |
| `/next` · `/cancel` | Find another partner in the same mode, or cancel a search or pending invitation. |
| `/rooms` · `/join` | Browse saved rooms or enter a shared key without saving it. |
| `/users` · `/leave` | See who's present or leave the current chat. |
| `/report` · `/block` | [Report a concern or stop a conversation](#report-or-block). |
| `/help` · `/quit` | Show help or exit HyzenShell. |

Use **PgUp** and **PgDn** to scroll through the current conversation. Start a message with `//` to send a literal slash.

## Report or block

**To report a concern**, enter `/report` at any connected command prompt, including in HyzenDev. Choose a category and, if offered, a person or room. Review the selection, then press **Y** to send or **N** to cancel. Save the reference number and UTC time. **F1** in the form shows available session IDs and your last receipt on this connection.

Reports go to the private moderation queue. They include the category, session references, context and time. No chat transcript is attached. You do not need to provide personal details. The limit is three accepted reports per ten minutes per IP address or signed-in GitHub account.

A complete command such as `/report spam` **submits immediately**. Categories are `harassment`, `threats`, `impersonation`, `spam`, `illegal` and `child-safety` (child sexual abuse or exploitation).

- **One-to-one chat** — `/block` ends the conversation and prevents those two sessions from matching again. You can report your previous partner for ten minutes on the same connection while idle or waiting.
- **HyzenDev** — `/block SESSION` leaves the workspace and blocks that sender's live chat for this sign-in. Replace `SESSION` with the sender's session ID from the report form.

**Complaints and follow-up** — Email [hyzen-control@proton.me](mailto:hyzen-control@proton.me) if you cannot connect, reach the reporting limit or want to follow up. Include your reference if you have one. Email reveals your sender address. Leave out passwords, invite keys and chat transcripts. Never forward suspected child abuse material.

## Privacy

- **Conversations** are live. The service keeps no chat history. Recipients can save copies. Keep passwords, tokens and private keys out of chat.
- **HyzenDev notes** persist after you leave. Access depends on repository and workspace permissions.
- **Service records** include session IDs, start times, IP addresses, the accepted terms version and GitHub IDs for HyzenDev. Session, report and moderation audit records have a default retention period of 180 days. See the [Privacy Notice](https://hyzenshell.duckdns.org/privacy) for details.
- **This device** can store room keys in plain text, a terms acceptance marker and a protected HyzenDev sign-in. Keep your profile private.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The terminal closes or the display is clipped | Launch from an open terminal with at least 30 columns and 10 rows. |
| The client asks for updated terms | Use the current client and scroll to the end of the terms before pressing **Y**. |
| An invite fails | Ask for a fresh key. Invitations expire and can only be used once. |
| GitHub asks for a code again | Check that **Remember this device** is on and that you're using the same OS account and profile. GitHub may require fresh authorization. |
| The client cannot connect | Check your network, system clock and access to `hyzenshell.duckdns.org` on port 443. After a disconnect, reconnect from the lobby and start a new chat. |

## Update or uninstall

**Update** by quitting HyzenShell, verifying the new download and replacing the executable. Keep the same profile to retain saved rooms and sign-in settings.

**To uninstall**, use `/logout` if you're signed in to HyzenDev. Quit the client and delete the executable or extracted folder. If you also want to erase local settings, review the profile folder first. Removing it deletes saved room keys and sign-in data.

| System | Default profile folder |
| --- | --- |
| Windows | `%APPDATA%\HyzenShell` |
| Linux | `~/.config/HyzenShell` or `$XDG_CONFIG_HOME/HyzenShell` |
| macOS | `~/Library/Application Support/HyzenShell` |

Linux and macOS also use `~/.hyzenshell/device.key` for remembered sign-ins. Removing it invalidates saved sign-ins across your local profiles. Shared HyzenDev notes and [service records](#privacy) remain on the server after uninstalling.

## Recent changes

- **v0.0.4** shows the complaint email on the report review screen in every chat mode and HyzenDev.
- **v0.0.3** added remembered HyzenDev sign-in on Linux and macOS.

## License

HyzenShell is proprietary software. You may use the official client free of charge for your own use. See `LICENSE` and `THIRD_PARTY_NOTICES.txt` in the release or run the client with `-licenses` to read both offline.
