# Battle.net

## How it works

accshift reads your Battle.net accounts from the launcher's local config file (`Battle.net.config`). When you switch, it reorders the account list so your target account is first, kills Battle.net, and relaunches it. Battle.net opens into the selected account.

## Adding accounts

Click **Add Account**. accshift launches Battle.net for you to log in. Once the new account appears in Battle.net's saved accounts, accshift detects it and adds it to the list.

Accounts that have previously logged in on this PC are also detected automatically.

## Switching

Click an account to switch. accshift:
1. Kills Battle.net
2. Reorders the saved accounts list (target first)
3. Relaunches Battle.net

The BattleTag (display name) is pulled from Battle.net's local cache when available.

## Settings

- **Battle.net path**: Auto-detected from registry and common install paths, can be overridden
- **Show last login**: Toggle last login time display
