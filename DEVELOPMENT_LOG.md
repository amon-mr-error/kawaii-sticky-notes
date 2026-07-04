# Kawaii Sticky Notes - Development Log & Troubleshooting

This document serves as a technical reference for problems encountered during the development of this application and how they were resolved. It is intended to help future maintainers (and ourselves) understand why certain technical decisions were made.

## 1. Linux Sandbox Crash
**Problem:** The Electron application would crash instantly upon launch on Linux with sandbox errors (e.g., related to namespaces or SUID sandboxes, typically on newer kernels like Ubuntu 24.04).
**Solution:** We had to run the app with the `--no-sandbox` flag. To make this persistent for packaged builds (like `.deb` and `.AppImage`), we added an `afterPack` hook in `package.json` (`scripts/afterPack.js`). This script injects a bash wrapper around the main executable that automatically passes the `--no-sandbox` argument every time the app starts.

## 2. Floating-Point Window Bounds Crash
**Problem:** The app would occasionally crash when saving or setting window positions, particularly when dragging companion GIFs or restoring window state. The error was `Error: bounds must be integers`.
**Solution:** JavaScript calculations for screen coordinates often produce floating-point numbers. Electron's `win.setBounds()` and related methods strictly require integers. We fixed this by wrapping calculations in `Math.round()` (e.g., `Math.round(x)`, `Math.round(y)`) before applying them to window bounds.

## 3. Empty State UI ("No notes yet") Persistently Showing
**Problem:** The empty state indicator (showing the cat icon and "No notes yet") was displaying at the bottom of the window even when there were active notes in the list.
**Solution:** The HTML `hidden` attribute (`<div hidden>`) was being overridden by the CSS rule `display: flex;` applied to `.empty-state`. We solved this by adding a global override at the top of our CSS: `[hidden] { display: none !important; }`. This ensures that when the JavaScript toggles `hidden = true`, the element is properly removed from the layout.

## 4. Single-Instance Lock Issues during Development
**Problem:** When running `npm start` to test development changes, the app would exit instantly without showing any errors, and changes were not reflected.
**Solution:** The system had an instance of the *packaged* version of the app already running in the background. Electron's `app.requestSingleInstanceLock()` prevents multiple instances. Because the packaged app held the lock, the dev instance immediately exited. We fixed this by forcefully killing all existing instances (`pkill -f "kawaii-sticky-notes"`) before running `npm start`.

## 5. System Icon vs. Application Icon Conflict (Linux Taskbar)
**Problem:** Even after updating the application's icon in `assets/icon.png`, the Linux taskbar (GNOME/KDE) continued to show an old pink sticky note icon.
**Solution:** Linux window managers heavily rely on `.desktop` files and system-wide icon caches rather than the icon bundled inside the Electron binary. The old icon was cached at `/usr/share/icons/hicolor/0x0/apps/kawaii-sticky-notes.png`. To fix this, we:
1. Copied the new icon to the user-local icon directories (`~/.local/share/icons/hicolor/.../apps/kawaii-sticky-notes.png`).
2. Cleared/Updated the icon cache using `gtk-update-icon-cache`.
3. Set the `icon` field in `package.json`'s `linux` build configuration to properly package the new icon in future releases.
