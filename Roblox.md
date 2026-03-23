# Roblox

## How it works

accshift stores your `.ROBLOSECURITY` cookie (encrypted with Windows DPAPI). Switching exchanges the cookie for a one-time auth ticket via the Roblox API and launches the player through `roblox-player:` protocol.

## Adding accounts

### Quick Login
Click **Add Account**. Enter the generated code on roblox.com or scan the QR code.

### Cookie paste
In Settings > Roblox, paste your `.ROBLOSECURITY` cookie. Accepts raw values, `.ROBLOSECURITY:"<value>"` format, and the full warning-prefix format.

## Switching

1. Exchanges stored cookie for an auth ticket
2. Kills Roblox
3. Launches player with the ticket

Also writes the cookie to registry for Roblox Studio.

## Cookie storage

Cookies are encrypted with Windows DPAPI. Only your Windows user account can decrypt them. Never stored in plaintext.
