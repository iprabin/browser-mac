# Browser for Mac

A fast, native macOS web browser with vertical tabs, spaces, split view and a command bar. Built with SwiftUI and WebKit.

## Download

Get the latest `Browser-<version>.dmg` from [Releases](../../releases/latest).

**Requirements:** a Mac with Apple silicon, macOS 26 or later.

## Install

1. Open the DMG and drag **Browser** to **Applications**.
2. Open Browser. macOS will say it cannot verify the app, because this build is not notarized by Apple.
3. Open **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the Browser message. Confirm once; after that it opens normally.

If you prefer the Terminal, this does the same thing:

```sh
xattr -dr com.apple.quarantine /Applications/Browser.app
```

## What is in this build

- Vertical tabs, pinned tabs and folders, spaces with their own themes
- Split view, Peek, Little windows, private windows
- Built-in ad blocking, reader mode, downloads, history, bookmarks and reading list
- A command bar for tabs, history, search and actions
- New tabs open from a prewarmed web view, links and typed addresses are preconnected, and background tabs unused for an hour give their memory back

Not in this build: iCloud tab sync and tabs from other devices. Those need an Apple-signed build.

## Notes

- This repository holds releases only.
- The app does not update itself. Check Releases for new versions.
