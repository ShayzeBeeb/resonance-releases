# BubbleGum downloads

BubbleGum is a voice and community chat app. This repository contains public app downloads and the Mac packaging recipe. The private development project is not published here.

## Windows — 0.2.0

- [Download for Windows](https://github.com/ShayzeBeeb/resonance-releases/releases/download/v1.20.0/Resonance-Setup-1.20.0.exe)
- [Release notes](https://github.com/ShayzeBeeb/resonance-releases/releases/tag/v1.20.0)

Open the installer to install BubbleGum for your Windows account. Existing installations can check for updates in Settings → Updates. The app displays version 0.2.0; the installer uses compatibility version 1.20.0 so older installations can update normally. Windows publisher signing is not configured, so Windows may show an unrecognized-app warning.

The redesigned workspace includes compact chat, stream and call views, stream Grid and Focus controls, and Windows GPU glass. Glass can still trail during fast window dragging; Windows snapping remains unavailable with the custom frame.

## Apple silicon Mac

[Download BubbleGum 2.10.0 for Mac](https://github.com/ShayzeBeeb/resonance-releases/releases/download/v2.10.0/BubbleGum-2.10.0-mac-arm64.dmg) · [Installation help](https://github.com/ShayzeBeeb/resonance-releases/releases/download/v2.10.0/BubbleGum-2.10.0-Mac-Readme.txt) · [SHA-256](https://github.com/ShayzeBeeb/resonance-releases/releases/download/v2.10.0/BubbleGum-2.10.0-mac-arm64.dmg.sha256)

Requires an Apple silicon Mac with macOS 13 or later. Glass uses native Liquid Glass when available and a translucent backdrop on earlier systems.

1. Quit BubbleGum and any Preview with Command-Q.
2. Open the disk image, drag BubbleGum to Applications, then open it from Applications.
3. This build uses an ad hoc signature and hasn’t been notarized by Apple. macOS may block the first launch. Review [Apple’s guidance on opening downloaded apps](https://support.apple.com/en-us/102445) before deciding whether to allow it. Keep system-wide security protections enabled.

Existing public installations keep their profile. Private Preview data stays separate. In 2.10.0, check for updates at sign-in or in **Settings → Updates**. BubbleGum checks GitHub automatically unless you switch this off. You choose when to download. BubbleGum checks the size and SHA-256 of the download and shows the disk image in Finder. Quit the app and drag the new copy to Applications to finish.

<!-- bubblegum-mac-arm64 {"version":"2.10.0","sha256":"9aa7d1627c4dbb8d73f2b75426c2a8f8812e4d148e8bf50ec138433e56fbf2b5","size":132885918,"notes":"BubbleGum for Apple silicon adds native Liquid Glass on supported Macs, smoother panels and Settings, and in-app update checks with verified downloads. Install updates in Finder."} -->

## About these downloads

Choose an installer from the release assets. GitHub’s automatic “Source code” archives contain only this downloads page and the packaging recipe; they are not the app or its private development source. The compiled Electron app contains extractable client code.
