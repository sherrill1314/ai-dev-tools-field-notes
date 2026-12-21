# Anarlog: Local-First Bot-Free Meeting Notepad Architecture

## What It Solves

Most AI meeting assistants require an automated bot to join video conference calls as a separate participant, routing raw audio through third-party cloud infrastructure. 

`fastrepl/anarlog` provides an open-source alternative built on native desktop tech (Rust/GPUI) that operates without injecting bots into call participant lists. Instead, it captures audio directly at the OS device level, executes speech-to-text on your local machine, and persists transcripts and agendas inside a local SQLite database.

## Quick Setup

### macOS (macOS 15 or later)

Install via Homebrew Cask:

```bash
brew install --cask anarlog
```

Alternatively, standalone DMG packages are provided via official releases.

### Linux (Debian & Ubuntu)

Anarlog maintains an official signed APT repository for system-managed updates:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://anarlog.so/apt/anarlog-archive-keyring.asc \
  | sudo tee /etc/apt/keyrings/anarlog.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/anarlog.asc

sudo tee /etc/apt/sources.list.d/anarlog.sources > /dev/null <<'EOF'
Types: deb
URIs: https://anarlog.so/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/anarlog.asc
EOF

sudo apt update && sudo apt install anarlog
```

AppImage, `.deb`, and Arch Linux PKGBUILD binaries are also available for Linux environments, alongside Windows x64 installers.

## Practical Caveats & Limitations

- **Transcription Engine Hardware Constraints:** Live on-device streaming transcription (via Soniqo or Apple Speech) is restricted to supported Apple Silicon Macs.
- **Batching on Non-Apple Silicon:** Built-in Whisper models run on-device across Apple Silicon, Windows, and Linux, but process audio in batches rather than live streaming. For x86-64 processors, the CPU must explicitly support `AVX2`, `FMA`, `F16C`, and `BMI2` instruction sets.
- **Intel Mac Fallback:** Intel-based Macs cannot run the local live engines directly and require pointing to a local transcription server or external provider.
- **Platform Maturity:** While macOS 15+ is stable, Windows and Linux packages are currently labeled as Beta builds.

## Related Open-Source Tools

- For automating structured data extraction and document workflows locally, inspect [sheetsnap-ai-invoice-to-excel](https://github.com/sherrill1314/sheetsnap-ai-invoice-to-excel).
- Run interactive parsing experiments directly in the [SheetSnap Cloud Run Web App](https://sheetsnap-650127435643.us-central1.run.app).
- Grab reusable extraction prompts and boilerplate from the [Free AI Invoice Starter Kit](https://yangster321.gumroad.com/l/free-ai-invoice-starter).
