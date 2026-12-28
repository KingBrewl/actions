# actions

Streamer.bot C# actions for a Twitch channel: chat commands, channel point rewards, alerts, a
sound board and a chat currency ("coppers"). **These run on a live stream.** This repo is public.

[README.md](README.md) has the trigger for every file, the groups, and how each feature behaves.

## Layout
- `commands/`, `alerts/`, `rewards/`, `sounds/`: one self-contained `CPHInline` class per file = one action.
- Sound files are not in the repo (`SoundsFolder` at the top of `sounds/sfx.cs`).

## How a change reaches the stream
Nothing is automatic. Merging or pushing changes nothing on stream: the file's full contents have
to be pasted into its Streamer.bot action, compiled there, and saved. So the repo and Streamer.bot
can drift in either direction.

- Before editing, compare the file with the code in Streamer.bot. `data/actions.json` in the
  Streamer.bot folder holds each action's code, base64 in `byteCode`. Read only, and only that file:
  other files in `data/` hold logins.
- Action names in Streamer.bot are not the file names (e.g. `!links`, `!info`, `First!`, `!sfx`).
- Code may be live from a branch that isn't merged. Check `git branch -a`, not only `main`, and
  `git status` for uncommitted work.

## Testing
No local build or tests: Streamer.bot's compiler is the only one that counts.
**Test Trigger is not a dry run.** It posts to real chat and can change stored coppers and counters.

## Traps
- The compiler only gives mscorlib: no `System.Linq`, `Regex`, `System.Net`, `System.Uri`, `JObject`
  or `JToken`. See "Adding your own commands" in the README.
- The coppers purse block is copied into `rewards/checkin.cs`, `alerts/coppers-events.cs` and
  `commands/coppers.cs`, `gamble.cs`, `deathroll.cs`. Change all five together.
- Those five actions must sit in the blocking `Coppers` queue, or balances can race.
- State lives in Streamer.bot's global and user variables. Renaming a variable or changing its
  format silently loses balances, quotes and counts.
- A new command also needs: its trigger in Streamer.bot, a line in `commands/commands.cs`, and the
  README table. A new sound also needs `Unlocked` in `sfx.cs` before chat can play it.
- The Discord invite is in both `commands/links.cs` and `alerts/discord.cs`.
- Twitch arguments differ between Streamer.bot versions, hence the fallback lists in `Arg(...)`.

## Never without the owner
- Paste into, edit, enable, disable or test anything in Streamer.bot, above all during a stream.
- Post to chat or any social account, or create, change or refund channel point rewards.
- Edit or delete Streamer.bot's stored variables or data files.
- Commit tokens, webhook URLs, stream keys or private details. This repo is public.
