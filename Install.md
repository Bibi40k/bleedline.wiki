# Install and macOS permissions

## Requirements

- macOS 12 or newer (Apple Silicon or Intel)
- Adobe InDesign 2023 (18.5) or newer
- For Process images: Adobe Photoshop 2024 (25.0) or newer, with Generative Fill

## Install or update

1. Download **Bleedline-<version>.pkg** from
   [Releases](https://github.com/Bibi40k/bleedline/releases).
2. Double-click it. If an older version is installed, the installer says
   **Update Bleedline**; your settings and licence are kept.
3. The installer is not signed by Apple yet, so the first time macOS may
   say it cannot check it. Open **System Settings → Privacy & Security**,
   scroll to the message about Bleedline, click **Open Anyway**, and run
   the installer again.
4. In InDesign: **Plugins → Bleedline**.
5. In Photoshop: **Plugins → Bleedline**, once. Leave the panel in your
   workspace (you can collapse it to an icon): Photoshop then opens it by
   itself every time it starts, and Process images runs Generative Expand
   through it without asking anything.

Bleedline runs in the background from the moment you log in. If the panel
says it is not running, click **Start Bleedline** in the panel, or open
Bleedline from Applications.

## Permissions macOS asks for

Each is asked once. Click **OK** / **Allow**:

- **Control InDesign / Photoshop**: that is how Bleedline works with your
  documents.
- **Access files in your Desktop (or Documents) folder**: needed when your
  documents are there.

Every Bleedline version is signed with the same certificate, so macOS
remembers these answers across updates.

## Uninstall

**⚙ Settings → Panel → Uninstall…** removes the plugins and the app (macOS
asks for your password to move the app to the Trash). Settings and licence
stay, in case you install it again.
