Unofficial Windows build of [Prism](https://github.com/Yigder/Prism) 1.9.0, built by GitHub Actions from the `mac-port` branch of [this fork](https://github.com/rakesh-mahapatro-456/Prism/tree/mac-port) (commit e2f9328d). Not made or supported by the Prism author.

**Credit:** Prism, all of its features and its design are the work of [Yigder](https://github.com/Yigder) and the Prism contributors. For the app itself, see the [original project](https://github.com/Yigder/Prism).

### Download
- **…windows-x64.exe**: the installer most people want
- **…windows-x64.msi**: the same app as an MSI package

The installer is not signed, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**. Allow Prism on private networks when the firewall asks (pairing with the phone needs it).

### New in this build
- In the full-window view the canvas fills the screen (it moved inside the cover's square, like a see-through box)
- Canvas loops stay sharp: a music video offered at 720p/1080p only at 60 fps no longer drops to 480p
- Songs that got "no video" before the Japanese title matching are looked up again once
- The installer now carries its own build number (1.9.4), so this and later builds replace the installed one properly

### Also in it, beyond the official 1.9.0
- Playlists longer than 100 songs load completely
- The queue panel can be closed; the player stays on the left with lyrics closed; the big cover is sharp
- YouTube video covers load at full size
- Romanized lyrics read Japanese kanji (optional 13 MB download in Settings → Lyrics & Sing); many more Japanese songs find their music video for the canvas
- The canvas plays in the full-window view; tall canvases sit beside the player with soft edges
- The Customize button can sit at the top of Home

Mac build: [Prism for Mac](https://github.com/rakesh-mahapatro-456/Prism/releases/tag/mac-1.9.0-4). Source: GPL-3.0.
