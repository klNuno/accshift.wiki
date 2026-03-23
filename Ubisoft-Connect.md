# Ubisoft Connect

## How it works

accshift detects Ubisoft accounts from savegame directories and saves auth snapshots. Switching restores the auth state and relaunches Ubisoft Connect.

## Adding accounts

1. Click **Add Account**
2. Ubisoft Connect closes and reopens
3. Log in with a different account
4. accshift detects the new account

Accounts with existing savegame directories are also detected automatically.

## Switching

1. Saves current auth
2. Kills Ubisoft Connect
3. Restores target auth
4. Relaunches

## Labels

Accounts are identified by UUID. Right-click > **Rename** to set a custom label.

## Forgetting accounts

Right-click > **Forget** removes the account. It won't reappear on refresh even if savegame directories still exist. Logging back in through Ubisoft Connect re-detects it.

## Settings

- **Ubisoft Connect path**: Override if auto-detection fails
