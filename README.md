# Luma for Mac

[한국어](README.ko.md) · **English** · [Releases](https://github.com/roypark0520/luma/releases)

**7-day free trial · US$20 once** · [Buy a Luma license](https://sunghun2.gumroad.com/l/hfijb)

Choose **Start 7-day trial** to use every feature for 168 hours. There is no automatic charge. After the trial, the launcher stops until you activate a license. Your saved settings and snippets remain on this Mac.

Use **Trial & license** in the menu bar or Settings to buy or restore access. Enter the license key from your Gumroad receipt. The same key works with Luma 1.9.0 and later.

Trial dates and the license key are stored in your Mac login keychain. For activation and periodic checks, Luma sends the product ID and license key to Gumroad. Luma does not send search terms, clipboard history, snippets or file names to Gumroad. An internet connection is required for activation.

Press **⌥ Space** to launch apps, find files, run system commands or reuse something you copied. Luma lives in the menu bar and keeps the Dock clear.

**Watch Luma 1.8.0 in action · 1:30**  
System commands start at 1:16.

https://github.com/user-attachments/assets/aa022d12-e00b-4f55-b27d-fdceb6295ec1

**[Download Luma 1.9.2 for Apple silicon](https://github.com/roypark0520/luma/releases/download/v1.9.2/Luma-1.9.2-macOS-arm64.zip)** · [SHA-256](https://github.com/roypark0520/luma/releases/download/v1.9.2/SHA256SUMS.txt)

**App updates** · Install this version manually once. Then go to Settings → General to check for and install signed updates. The app checks GitHub daily while running. Automatic installation is off by default.

macOS 14 or later · Apple silicon (M-series) · English, 한국어, 日本語, 简体中文

## 18 system commands

Press **⌥ Space**, type `sys` and press **Return** to open System Settings. You can also type a full command name such as `Lock Screen`. Type **`!`** or press **⌘7** to browse all commands.

> [!WARNING]
> Pressing **Return** on a command or clicking its result runs it without a second prompt from Luma. `em` empties the Trash permanently. Save your work before restarting, shutting down or logging out.

| Keyword | Action | Keyword | Action |
| --- | --- | --- | --- |
| `sys` | Open System Settings | `ss` | Open Screenshot |
| `dm` | Toggle Dark Mode | `mt` | Toggle mute |
| `lk` | Lock the screen | `ds` | Put the display to sleep |
| `sl` | Put your Mac to sleep | `lo` | Log out |
| `rs` | Restart your Mac | `sd` | Shut down your Mac |
| `wf` | Turn Wi-Fi on or off | `bt` | Open Bluetooth settings |
| `ip` | Copy the local IPv4 address | `cl` | Clear the current clipboard, keeping history |
| `rh` | Toggle hidden files in Finder | `ej` | Eject all ejectable local disks |
| `fq` | Open the Force Quit window | `em` | Empty Trash |

- In **Settings → System Commands**, change keywords or disable individual commands. Click the star or press **⌘D** on a result to pin it to the top of the list.
- Existing app aliases, web searches, quicklinks and workflows take priority. If you already use `em`, type `!em` to find Empty Trash.
- Use the terminal icon in the workflow editor to add commands. The six commands `em`, `cl`, `fq`, `rs`, `sd` and `lo` can only run individually. Some commands require macOS Automation or Accessibility access.

<img src="quicklinks.png" width="660" alt="Luma showing the Quicklinks menu with keyboard shortcuts">

## Get started

1. Download the **macOS-arm64.zip** asset. The automatic GitHub source archives contain this guide and screenshots only.
2. Quit any running copy of Luma. Unzip the download, move **Luma.app** to **Applications** and open it.
3. Choose **Start 7-day trial** or enter your purchased license key and select **Activate**.
4. Press **⌥ Space**, type a name and use **↑ ↓** and **Return**. Press **Esc** to close. Use **⌘ ,** to open Settings and change the shortcut, language, login behavior or menu bar icon.

Luma 1.9.2 is signed with Developer ID and notarized by Apple. The ticket is attached to the app. To verify your download, run `shasum -a 256 Luma-1.9.2-macOS-arm64.zip` in the download folder and compare the result with the linked SHA-256 checksum.

## Try it

| Type or press | What happens |
| --- | --- |
| `pdf design notes` | Find PDFs with both words anywhere in the name, including `Design review notes.pdf`. |
| `/report` · `ext report` | Search files only, or limit results to connected external drives. |
| `125 * 4 + 50` | Press Return to copy `550`. |
| `g SwiftUI` · `y SwiftUI` | Open Google or YouTube in your browser. |
| **⌃⌥V** | Open clipboard history once enabled in Settings. |
| **⌘2** · **⌘3** · **⌘4** | Choose a snippet, quicklink or workflow. |
| **⌘5** · **⌘6** | Arrange windows or browse files. |
| `!` · **⌘7** | Browse system commands. |
| **⌘K** | Show actions for the selected result. |

<img src="calculator.png" width="600" alt="Luma displaying a calculation and the Copy result action">

## Search, permissions and privacy

With Korean initial search enabled, try `ㅇㅅㅍㄱ` for 인사평가. Combine two or more consecutive initials with ordinary words in indexed filenames.

On macOS 27.3, review [System & App Protection Override](https://support.apple.com/en-us/149699). Choosing specific apps can limit window management and automatic paste to those apps.

- Luma combines Spotlight with an in-memory list of file names from your home folders, connected cloud folders and local external drives. Grant access only to the locations you want to search. **Settings → Files** shows progress, exclusions and a rescan button. Hidden paths, app internals and most of Library are skipped. Unavailable cloud folders or denied permissions may leave gaps. Up to 50 file results are shown.
- Clipboard history is **off by default**. When enabled, it keeps an encrypted local history with no default expiry. Set a retention limit if needed. Pause before copying sensitive data. Turning recording off clears saved and pinned items. Snippets are stored separately as plain text.
- Window management and automatic pasting use macOS Accessibility access. You can still search and launch apps without it. Web searches, translations and website shortcuts send the relevant query or address to the chosen service when invoked.

## Feedback

[Report a problem](https://github.com/roypark0520/luma/issues) with your macOS version, Luma version, steps and expected result. Replace private file names and clipboard contents with examples. Never post your license key.
