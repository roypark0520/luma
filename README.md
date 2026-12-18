# Luma for Mac

[한국어](README.ko.md) · **English** · [Releases](https://github.com/roypark0520/luma/releases)

Press **⌥ Space** to launch apps, find files, run shortcuts or reuse something you copied. Luma lives in the menu bar and keeps the Dock clear.

**Watch Luma in action · 1:30**

https://github.com/user-attachments/assets/ec120341-8120-4297-b810-7706e9e7d127

**[Download Luma 1.7.6 for Apple silicon](https://github.com/roypark0520/luma/releases/download/v1.7.6/Luma-1.7.6-macOS-arm64.zip)** · [SHA-256](https://github.com/roypark0520/luma/releases/download/v1.7.6/SHA256SUMS.txt)

macOS 14 or later · Apple silicon (M-series) · English, 한국어, 日本語, 简体中文

## New in 1.7.6

With Korean initial search enabled, try `ㅇㅅㅍㄱ` for 인사평가. Combine two or more consecutive initials with ordinary words in indexed filenames. Luma refreshes affected folders after file change notifications, respects input changes when focus moves to another app and protects newer clipboard history against stale writes.

<img src="quicklinks.png" width="660" alt="Luma showing the Quicklinks menu with keyboard shortcuts">

## Get started

1. Download the **macOS-arm64.zip** asset. The automatic GitHub source archives contain this guide and screenshots only.
2. Quit any running copy of Luma. Unzip the download, move **Luma.app** to **Applications** and open it.
3. Press **⌥ Space**, type a name and use **↑ ↓** and **Return**. Press **Esc** to close. Use **⌘ ,** to open Settings and change the shortcut, language, login behavior or menu bar icon.

This build is ad hoc signed. It has no Developer ID signature or Apple notarization. macOS may block the first launch. Only proceed if you trust this download. You can check the ZIP against the linked checksum with `shasum -a 256 Luma-1.7.6-macOS-arm64.zip` in the download folder. See [Apple’s guidance on opening apps](https://support.apple.com/en-us/102445).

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
| **⌘K** | Show actions for the selected result. |

<img src="calculator.png" width="600" alt="Luma displaying a calculation and the Copy result action">

## Search, permissions and privacy

On macOS 27.3, review [System & App Protection Override](https://support.apple.com/en-us/149699). Choosing specific apps can limit window management and automatic paste to those apps.

- Luma combines Spotlight with an in-memory list of file names from your home folders, connected cloud folders and local external drives. Grant access only to the locations you want to search. **Settings → Files** shows progress, exclusions and a rescan button. Hidden paths, app internals and most of Library are skipped. Unavailable cloud folders or denied permissions may leave gaps. Up to 50 file results are shown.
- Clipboard history is **off by default**. When enabled, it keeps an encrypted local history with no default expiry. Set a retention limit if needed. Pause before copying sensitive data. Turning recording off clears saved and pinned items. Snippets are stored separately as plain text.
- Window management and automatic pasting use macOS Accessibility access. You can still search and launch apps without it. Web searches, translations and website shortcuts send the relevant query or address to the chosen service when invoked.

## Feedback

[Report a problem](https://github.com/roypark0520/luma/issues) with your macOS version, Luma version, steps and expected result. Replace private file names and clipboard contents with examples.
