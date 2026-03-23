# Epic Games

## How it works

accshift saves snapshots of Epic Games Launcher auth files. Switching restores the saved session and relaunches the launcher.

## Adding accounts

1. Click **Add Account**
2. The launcher closes and reopens with a fresh login
3. Log in normally
4. accshift detects and saves the new account

## Switching

1. Saves current session
2. Kills the launcher
3. Restores target session
4. Relaunches

## Labels

Accounts are identified by ID. Right-click > **Rename** to set a custom label.

## Settings

- **Epic Games path**: Override if auto-detection fails
