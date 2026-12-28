<p align="center"><img src="silica.png" alt="" width="100"></p>

<h1 align="center">Silica for Windows</h1>

<p align="center">
  Browse the web, take notes and edit documents in the same window.
</p>

<p align="center">
  <a href="https://mysilica.vercel.app/">Try the interactive demo</a> ·
  <a href="https://github.com/HTToporik/Silica/releases/latest">Download for Windows x64</a> ·
  <a href="https://github.com/HTToporik/Silica/issues">Report an issue</a>
</p>

## What you can do

- Organize tabs into workspaces. Keep them on the side or at the top, or choose **Drib** to hide the toolbar until you need it.
- Split a window to keep a reference page next to your notes or a document.
- Work on text files, spreadsheets, presentations and PDFs in tabs using the included LibreOffice components.
- Personalize the start page with wallpapers, a calendar, a focus timer and other widgets. Adjust the blur and refraction of Liquid Glass, or turn it off.
- Import bookmarks and history from Chrome, Edge, Brave or Firefox.

## Install

1. Open [Releases](https://github.com/HTToporik/Silica/releases/latest) and download the `.exe` and its `.sha256` file. The installer contains the browser and document editors, so setup works offline.
2. In PowerShell, run `Get-FileHash .\SilicaSetup-0.6.0.exe -Algorithm SHA256` in your download folder. Compare the result with the published checksum. The installer is unsigned, so Windows may show an unknown publisher warning.
3. Close any running copy of Silica, then start the installer. Choose **Just me** or **Everyone**. Installing for everyone requires administrator approval. Allow about 2 GiB for the installed app and extra temporary space during setup.

The app supports English and Russian. Use **Settings → General** to change languages. If the interface feels slow, try disabling Liquid Glass in **Settings → Appearance**.

## About this repository

This is the official distribution and issue tracker for Silica. It contains release documentation and Windows downloads. Third-party notices and licenses are included with the installed application. See [the release history](https://github.com/HTToporik/Silica/releases) for checksums and known limitations.
