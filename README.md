# Win TOTP — downloads

Windows downloads for Win TOTP, a desktop authenticator that shows the same 6-digit codes as Google Authenticator.

**[Download the latest release](https://github.com/cjayasur/desktop-totp-releases/releases/latest)**: get `Win-TOTP.exe` under **Assets**, then double-click it. No Python install needed.

- The exe is unsigned, so Windows SmartScreen may say "Windows protected your PC". Click **More info → Run anyway** the first time.
- No accounts are included. Secrets are stored in each PC's Windows Credential Manager, so add your accounts by QR code on each machine.
- Check the download against the SHA-256 checksum in the release notes with `Get-FileHash .\Win-TOTP.exe` in PowerShell.
