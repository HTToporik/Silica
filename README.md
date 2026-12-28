<p align="center"><img src="silica.png" alt="" width="100"></p>

<h1 align="center">Silica for Windows</h1>

<p align="center">
  Browse the web, take notes and edit documents in the same window.
</p>

<p align="center">
  <a href="https://mysilica.vercel.app/">Try the interactive demo</a> ·
  <a href="https://github.com/HTToporik/Silica/releases/latest/download/SilicaInstaller.exe">Download SilicaInstaller.exe</a> ·
  <a href="https://github.com/HTToporik/Silica/releases/latest">Offline installer</a> ·
  <a href="https://github.com/HTToporik/Silica/issues">Report an issue</a>
</p>

## What you can do

- Organize tabs into workspaces. Keep them on the side or at the top, or choose **Drib** to hide the toolbar until you need it.
- Split a window to keep a reference page next to your notes or a document.
- Work on text files, spreadsheets, presentations and PDFs in tabs using the included LibreOffice components.
- Personalize the start page with wallpapers, widgets and optional holiday decorations. Choose Liquid Glass, Acrylic, Mica or Mica Alt in **Settings → Appearance**.
- Arrange extension icons in a horizontal strip next to the start page controls. Keep several extension menus open and drag their windows within the browser.
- Import bookmarks and history from Chrome, Edge, Brave or Firefox.
- Save form details in a Windows-protected vault. Check for updates under **Settings → About Silica**.
- Connect Silia to an OpenAI-compatible provider. Continue chats in a full tab, attach files and choose which widgets to share. Tab screenshots are opt-in for each request. Ordinary form fields and drafts can appear in screenshots. See [the 0.8.0 notes](0.8.0.md) for privacy details.

## Install

1. Download [SilicaInstaller.exe](https://github.com/HTToporik/Silica/releases/latest/download/SilicaInstaller.exe) and its [SHA-256 file](https://github.com/HTToporik/Silica/releases/latest/download/SilicaInstaller.exe.sha256). In PowerShell, run `Get-FileHash .\SilicaInstaller.exe -Algorithm SHA256` and compare the result with the checksum. The installer is unsigned, so Windows may show an unknown publisher warning.
2. Save open documents and close Silica. Open the installer and choose the browser version. The latest stable release is selected by default. The list comes from GitHub and includes releases with a compatible Windows x64 archive. Back up important profile data before installing an older version.
3. Choose **Just me** or **Everyone**, review the graphics settings, then select **Download and install**. Installing for everyone requires administrator approval. Setup downloads the selected `.tar.gz` package and checks its size, SHA-256 and file manifest. Allow about 2 GiB for the installed app plus temporary space.

For offline installation, download `SilicaSetup-<version>.exe` and its checksum from the [release history](https://github.com/HTToporik/Silica/releases). The offline installer includes the browser and document editors for that version.

The app supports English and Russian. Use **Settings → General** to change languages. If the interface feels slow, try disabling material effects in **Settings → Appearance**.

## About this repository

This is the official distribution and issue tracker for Silica. It contains release documentation and Windows downloads. Third-party notices and licenses are included with the installed application. See [the release history](https://github.com/HTToporik/Silica/releases) for checksums and known limitations.
