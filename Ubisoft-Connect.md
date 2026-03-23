# Ubisoft Connect

## How it works

accshift detects Ubisoft accounts from the savegames and spool directories in your Ubisoft installation. It saves snapshots of each account's authentication state and swaps them when switching.

## Adding accounts

Click **Add Account**. accshift:
1. Saves the current account's auth state
2. Kills Ubisoft Connect
3. Clears the current session
4. Relaunches Ubisoft Connect
5. You log in with a different account
6. accshift detects the new account UUID and saves its auth

Accounts are also discovered automatically from existing savegame directories.

## Switching

Click an account to switch. accshift:
1. Saves the current auth snapshot
2. Kills Ubisoft Connect
3. Restores the target account's auth files
4. Relaunches Ubisoft Connect

## Labels

Ubisoft accounts are identified by UUID. You can set a custom label via right-click > **Rename**.

## Forgetting accounts

Right-click > **Forget** removes the account from accshift. The account won't reappear on refresh even if its savegame directory still exists on disk. If you log back into that account through Ubisoft Connect, it will be re-detected.

## Settings

- **Ubisoft Connect path**: Auto-detected, can be overridden
- **Show last login**: Toggle last login time display
