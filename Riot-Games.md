# Riot Games

## How it works

accshift saves snapshots of your Riot Client session files. Switching restores the saved session and relaunches the Riot Client. Works for Valorant, League, and any Riot game.

## Adding accounts

1. Click **Add Account**
2. The Riot Client closes gracefully and reopens with a fresh login page
3. Log in (2FA supported)
4. Make sure "Stay signed in" is checked
5. accshift captures the session automatically

"Stay signed in" is required. Without it, the tokens are temporary and switching won't work.

## Switching

1. Gracefully shuts down the Riot Client
2. Backs up the current session
3. Restores the target session
4. Relaunches the Riot Client

## Recapturing a session

If a session expires or stops working, log into the account normally, then right-click > **Capture Session**.

## Settings

- **Riot Client path**: Override if auto-detection fails
