# Slash Commands

## Contract and Boosting

- `/contract` — Create a contract signup/boost workflow in the current channel.
- `/join-contract` — Add a farmer or guest to an existing contract.
- `/boost` — Mark the current booster as boosting.
- `/skip` — Move the current booster to the end of the boost order.
- `/unboost` — Mark a farmer as unboosted.
- `/prune` — Remove a farmer from the signup/boost list.
- `/change` — Update contract settings and boost order options.
- `/boost-order` — Interactive interview to reorder boost order.
- `/catalyst` — Alias for `/boost-order`.
- `/custom-boost-order` — Create, preview, and publish custom boost orders (see [Custom Boost Order](Custom-Boost-Order)).
- `/update` — Refresh contract data/status for the current contract.
- `/change-one-booster` — Change one booster entry in the running contract.
- `/change-start` — Update planned contract start timing.
- `/change-speedrun-sink` — Change speedrun sink settings.
- `/contract-settings` — Show configurable settings for the current contract.
- `/toggle-contract-pings` — Toggle sticky contract ping behavior.
- `/bump` — Redraw the boost list timeline.

## Reporting and Analysis

- `/contract-report` — Generate a report for a contract.
- `/teamwork` — Run teamwork evaluation.
- `/speedrun` — Run speedrun-related calculations/tools.
- `/estimate-contract-time` — Estimate contract completion time.
- `/cs-estimate` — Run CS estimate tools.
- `/coopeta` — Estimate coop completion from current rate/time.
- `/predictions` — Show prediction tools/pages.
- `/leaderboard` — Show leaderboard pages/data.
- `/stones` — Show stones tools/pages.
- `/timer` — Start/manage bot timer tools.

## Utility

- `/artifact` — Show artifact helper tools.
- `/link-alternate` — Link alternate account/player entries.
- `/calc-contract-tval` — Calculate contract T-value.
- `/coop-tval` — Calculate coop T-value.
- `/rename-thread` — Rename the current contract thread.
- `/seteggincname` — Set or update a player's Egg, Inc. in-game name.
- `/remove-dm-message` — Remove a DM tracking message.
- `/help` — Show bot help and attributions.
- `/privacy` — Show privacy information.

## Sinks and Volunteering

- `/volunteer-sink` — Volunteer as sink for speedrun flow.
- `/voluntell-sink` — Tell/assign sink volunteers.

## Global / DM Commands

- `/token-edit` — Edit tracked token records.
- `/register` — Register player/profile information.
- `/virtue` — Virtue command/tools.
- `/rerun-eval` — Re-run evaluation for a contract.
- `/launch-helper` — Launch helper command for event tooling.
- `/launch-planner` — Interactive dialog for rocket launch, fuel tracking, and event planning.
- `/events` — Event helper commands.

## Optional Command

- `/fun` — Fun command set (only enabled when `NO_FUN` feature flag is not set).

## Admin Commands

- `/admin-contract-list` — List all running contracts.
- `/admin-reload-contracts` — Force reload Egg, Inc. contract data.
- `/admin-get-contract-data` — Retrieve raw contract/co-op JSON data.
- `/list-roles` — Show role usage for a contract.
- `/admin-guildstate` — Guildstate admin command with guild override.
- `/admin-members` — Show admin member details.
- `/active-contracts` — Show active contracts overview.
- `/admin-set-guild-setting` — Set a guild setting.
- `/admin-get-guild-settings` — Get guild settings.
- `/status-message` — Set the next bot status message.
