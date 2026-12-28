# Install John on your Mac

John is a free research preview of a private AI assistant for the Mac. Speech, voice and the AI all run on your
Mac; nothing you say or type is sent anywhere unless you approve it.

## What you need

- A Mac with **Apple Silicon** (M1 or later) and **macOS 14 Sonoma** or newer
- About **25 GB** of free disk space (most of it is the local AI model)
- **16 GB of memory or more** recommended (8 GB works with a smaller, simpler model)
- Internet for the first install (about 20 GB of downloads, mostly the AI model)

## Install (one line)

Open **Terminal** (Applications → Utilities) and paste:

```bash
curl -fsSL https://github.com/nagarajuRNH/john-ai-voice-assistant/releases/latest/download/get-john.sh | zsh
```

It takes 10–30 minutes, depending on your internet. No admin password is needed.

### Or install by hand

1. Download **John-mac.zip** from the [latest release](https://github.com/nagarajuRNH/john-ai-voice-assistant/releases/latest).
2. Double-click it to unzip.
3. In Terminal, type `zsh ` (with a space), drag **install.sh** from the unzipped folder into the window, and press
   Return.

## What the installer does

- Copies John into `~/.john-assistant` and **John.app** into `~/Applications`.
- Sets up Python 3.12 just for John (with [uv](https://github.com/astral-sh/uv)).
- Downloads the voice and speech models from their official sources and checks each one against a fixed
  checksum.
- Installs [Ollama](https://ollama.com) if you don't have it, and downloads the Gemma 4 AI model sized for your
  Mac's memory.
- John.app isn't signed by an Apple-registered developer yet, so the installer removes the "downloaded from the
  internet" flag from John.app only. That way macOS lets it open. You can check its signature with
  `codesign --verify --deep ~/Applications/John.app`.

## First start: three permissions

A setup window asks for:

| Permission | Why |
|---|---|
| **Microphone** | to hear you, only after you start John (menu bar, ⌥Space, or "Hey John" if you turn it on) |
| **Accessibility** | to click and type when you ask him to do a task |
| **Screen Recording** | to read windows and web pages, to find buttons |

Anything risky (paying, deleting, sending, publishing, asking a cloud AI) always waits for your OK.

## Use it

- Click **John** in the menu bar, or press **⌥ Option + Space**, and ask.
- Try: *"Find the PDFs in my Downloads folder"*, *"Open Wikipedia and tell me when Python first came out"*,
  *"Write a Python script that totals the numbers in a CSV file"*.

## Updates

New versions come in stages. Once a day John checks this project's releases page; when there's a new version,
an **↑** appears next to John in the menu bar and the menu shows **Update available**. To update, run the same
install line again. Your settings, memory and voice profile stay.

The check is one plain web request to GitHub, with no ID or data about you. Turn it off by setting
`"check_updates": false` in `~/.john-assistant/config.json`. You can also click **Watch → Custom → Releases** on
this GitHub page to get an email for each new version.

## Uninstall

1. Quit John (menu bar → Quit John).
2. In Terminal:
   ```bash
   rm -rf ~/Applications/John.app ~/.john-assistant
   ```
3. Optional: remove Ollama and its models (`~/.ollama`) if you don't use them for anything else.
4. Optional: remove John from System Settings → Privacy & Security (Microphone, Accessibility, Screen
   Recording).

## Help

Open an issue on this GitHub page. John's log is at `~/.john-assistant/john.log` (menu bar → Open log). Read it
before you share it: it may contain things you asked John.
