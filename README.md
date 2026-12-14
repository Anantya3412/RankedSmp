# RECXMC Rank Roulette

Paper 1.21.11, Java 21. Build with the included GitHub Actions workflow (no local Maven needed).

## Commands
- `/rankedsmp reroll` — OP rerolls their own rank.
- `/rankedsmp reroll <player>` — OP rerolls one online player.
- `/rankedsmp reroll all` — OP rerolls **every eligible online player, including players who already have a rank**. Each gets a 10-second animation and a new rank.
- `/rankedsmp rank [player]` — view a rank.
- `/rankedsmp reload` — reload config.

Permission: `recxmc.rankedsmp.admin` (default OP).

## Rank allocation
Ranks are unique from `ranks.minimum` to `ranks.maximum`. On `reroll all`, old ranks belonging to all targeted online players are released before fresh unique ranks are allocated. Offline players keep their saved ranks, which remain reserved. If there are not enough free rank numbers, increase `ranks.maximum` or bring fewer players online.

Rank data is stored in `plugins/RECXMCRankRoulette/ranks.yml`.

The plugin applies prefixes using Bukkit scoreboard teams for TAB and nametags. If another plugin also manages player teams/prefixes, test compatibility and disable its competing prefix hook. This starter does not import rank data from the separate Ranked SMP plugin.
