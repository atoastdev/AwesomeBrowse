# AwesomeBrowse 26 — 26100-nobackend (build v26.113.850)

AwesomeBrowse 26 is the first general-availability release of the new RenovoBlue line, built with PyQt6 and Qt WebEngine. It keeps the Renovo browser's profiles, sidebar, workspaces and Chromium extension compatibility while adding an optional local Python extension system.

## Features

- Floating tabs, keyboard navigation, page find, reader mode, and command palette
- Illustrated themes and matching wallpapers
- Tab groups, workspaces, notes, web panels and homepage website widgets
- Isolated homepage news islands, one glass card per RSS feed, with persistent show/hide settings
- Chrome extension compatibility for content scripts, storage and i18n
- Built-in RAM limiter, disk cache for normal profiles, and profile-scoped privacy settings
- YouTube Music sidebar player with an optional catMP mini player
- Optional native Python extensions downloaded from a SHA-256-pinned manifest or installed from a trusted `.py` file
- Profile import for Chromium-family bookmarks and history, and Firefox bookmarks, history and cookies
- Refreshed AwesomeBrowse 26 onboarding and a RenovoBlue / RenovoLegacy interface selector

## System requirements

Python 3.10+, PyQt6 6.6+, PyQt6-WebEngine 6.6+, and psutil. QtMultimedia bindings are included with PyQt6; Linux users also need the Qt system libraries listed below.

Debian / Ubuntu:

    sudo apt install python3 python3-venv \
        libnss3 libasound2 libxkbcommon-x11-0 libgl1 \
        libxcb-cursor0 libxcb-icccm4 libxcb-keysyms1 \
        libxcb-shape0 libxcb-xinerama0 libxcb-xkb1

Fedora:

    sudo dnf install python3 python3-virtualenv \
        nss alsa-lib libxkbcommon-x11 mesa-libGL \
        xcb-util-cursor xcb-util-wm

Arch:

    sudo pacman -S python nss alsa-lib libxkbcommon xcb-util-cursor \
        xcb-util-wm gl

## Install

    git clone https://github.com/atoastdev/awesomebrowse.git
    cd awesomebrowse
    ./install.sh

The installer creates an empty `extensions` directory. Public packages include a pinned-hash download manifest but do not bundle the extension `.py` files. Open **Extension Store** and choose **Download** on an extension; AwesomeBrowse checks its SHA-256 hash before installing it for the current profile. Extensions also appear in **Manage extensions**, where they can be enabled, disabled, configured, or uninstalled. This development checkout includes local RenovoBlue extension files on the developer's machine; Git ignores those `.py` modules. Python extensions can access files, profile data, cookies and the network, so only install code from sources you trust.

Run it with:

    awesomebrowse

Or with flags:

    awesomebrowse --private
    awesomebrowse --profile <id>
    awesomebrowse --safe-mode

## Uninstall

    rm ~/.local/bin/awesomebrowse
    rm ~/.local/share/applications/awesomebrowse.desktop
    rm -rf .venv

Profile data lives at `~/.local/share/AwesomeBrowse/AwesomeBrowse2/`. Delete that folder too if you want to remove everything.

## Known limitations

- The proxy extension configures HTTP or SOCKS5 proxy routing for the next browser launch. It is not a VPN and does not support proxy credentials.
- The importer reads Chromium-family bookmarks and history, and Firefox bookmarks, history and cookies. Chromium-family cookies are encrypted by the source browser and are not migrated by this release.
- Chrome extensions are supported through a compatibility layer (content scripts, chrome.storage, chrome.runtime, chrome.i18n). Extensions that need a background service worker, webRequest blocking, or native messaging will install but those parts remain idle.
- BrowserBench performance depends on the QtWebEngine build, system graphics drivers and test workload. RenovoBlue uses the installed QtWebEngine Chromium engine.
- The hard heap cap relies on Chromium flags honoured by your QtWebEngine build. If your distro patches QtWebEngine, the cap may be ignored.
- Tab sleeping uses Chromium's Discarded lifecycle state. A tab with unsaved form data can lose that data when slept.

## Licence

GPL-3.0. See LICENSE.
