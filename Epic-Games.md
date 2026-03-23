# Epic Games

## How it works

accshift saves snapshots of your Epic Games Launcher authentication files. When you switch accounts, it restores the saved session and relaunches the launcher.

## Adding accounts

Click **Add Account**. accshift:
1. Kills the Epic Games Launcher
2. Clears the current auth session
3. Relaunches the launcher
4. You log in normally
5. accshift detects the new account and saves its session

## Switching

Click an account to switch. accshift:
1. Saves the current account's auth snapshot
2. Kills the Epic Games Launcher
3. Restores the target account's session files
4. Relaunches the launcher

## Labels

Epic accounts are identified by their account ID. You can set a custom label for each account via right-click > **Rename** to make them easier to identify.

## Settings

- **Epic Games path**: Auto-detected, can be overridden
- **Show last login**: Toggle last login time display
