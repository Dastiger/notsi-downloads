# Notsi

Write an email, plan a project, or learn something new with Claude Code or Codex. Pick a starting point, add the details in your own words, then review the message before sending.

[**Download Notsi**](https://github.com/Dastiger/notsi-downloads/releases) · [Watch the 21-second demo](https://github.com/Dastiger/notsi-downloads/raw/refs/heads/main/media/Notsi-demo.mp4) · [Report an issue](https://github.com/Dastiger/notsi-downloads/issues)

![Notsi home screen with three editable starter cards](media/home.png)

## Choose your download

This is an **unsigned preview**. Windows setup was tested in an isolated environment. The Mac packages are experimental browser launchers and have not been run on macOS. They are not notarized. Keep your operating system's security protections enabled.

| Your computer | File in [Releases](https://github.com/Dastiger/notsi-downloads/releases) |
| --- | --- |
| Windows 64-bit, Intel or AMD | Notsi-Windows-x64.zip |
| Mac with an Apple chip | Notsi-macOS-arm64.zip |
| Mac with an Intel processor | Notsi-macOS-x64.zip |

On a Mac, open **Apple menu → About This Mac** to check the chip. Download the matching ZIP from the release assets. GitHub's automatic source archives contain only this guide and media.

## Get started

**Windows** — Extract the entire ZIP to a folder you plan to keep. Open **Notsi.exe** and stay online while it downloads the required components. It starts a local background service and registers to run when you sign in. Closing the window leaves the service running.

**Mac** — Extract the ZIP and open **Notsi.command**. Keep Terminal open while you work. On first use, paste the private setup code from Terminal into the local Notsi page. Press **Control+C** in Terminal to stop the service. If macOS blocks the launcher, stop and report the issue.

**First chat** — Create a Notsi account on your computer. Connect one supported AI account, then choose **Make a plan**. Add a goal and deadline, review the draft and send it when ready. You may need a separate subscription and provider software. The demo shows drafting only and sends no requests to an AI provider.

![An editable plan for a neighbourhood picnic](media/plan.png)

## Privacy and safety

Notsi runs a local service at 127.0.0.1 on port 4173. Your chosen AI service can receive prompts and file contents. Only allow access to folders you intend to share and review requests before approving actions. Never post setup codes, passwords, private logs or personal documents in a public issue.

Use the SHA256SUMS.txt file in each release to check file integrity. Updates are manual. This repository publishes downloads and documentation only. Third-party notices are included in the packages.
