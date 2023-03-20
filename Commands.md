# Overview

- [/apistatus](Commands#apistatus)
- [/bmaptop](Commands#bmaptop)
- [/bpb](Commands#bpb)
- [/btop](Commands#btop)
- [/bwr](Commands#bwr)
- [/db](Commands#db)
- [/help](Commands#help)
- [/invite](Commands#invite)
- [/map](Commands#map)
- [/maptop](Commands#maptop)
- [/mode](Commands#mode)
- [/nocrouch](Commands#nocrouch)
- [/pb](Commands#pb)
- [/profile](Commands#profile)
- [/random](Commands#random)
- [/recent](Commands#recent)
- [/report](Commands#report)
- [/setsteam](Commands#setsteam)
- [/top](Commands#top)
- [/unfinished](Commands#unfinished)
- [/wr](Commands#wr)

# `/apistatus`

This command will give you some information about the
[GlobalAPI](https://kztimerglobal.com/swagger/index.html?urls.primaryName=V2)'s current status. It
uses [this website](https://health.global-api.com/endpoints/_globalapi) for fetching that
information and displays different messages depending on the current stats. If everything is fine,
it should look something like this:

![apistatus](https://dawn.sh/schnosebot/apistatus.png)

# `/bmaptop`

This command will fetch the top 100 (or less, if there are less than 100 completions) records on a
particular bonus. You are required to specify a `map_name` and may also specify the following
options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.
- `course`: this can be any integer between 1-255.
  - If you either don't specify this, or put in `0`, the bot will default to `1`.

If the command is successful, the resulting output should look something like this:

![bmaptop](https://dawn.sh/schnosebot/bmaptop.png)

# `/bpb`

This command will fetch a player's personal best on a particular bonus. You are required to specify
a `map_name` and may also specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `player`: this can be any string. The bot will try its best to interpret it as something useful.
  If you want to help it with that, specify one of the following:
  - a `SteamID`, e.g. `STEAM_1:1:161178172`, `U:1:322356345` or `76561198282622073`
  - a `Mention`, e.g. `@MyBestFriend`
  - a player's name, e.g. `AlphaKeks`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a SteamID set, the command will fail. To save a mode preference in the
    database, see [`/setsteam`](commands#setsteam).
- `course`: this can be any integer between 1-255.
  - If you either don't specify this, or put in `0`, the bot will default to `1`.

If the command is successful, the resulting output should look something like this:

![bpb](https://dawn.sh/schnosebot/bpb.png)

# `/btop`

This command will fetch the top 100 world record holders for bonuses. You may specify the following
options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.

If the command is successful, the resulting output should look something like this:

![btop](https://dawn.sh/schnosebot/btop.png)

# `/bwr`

This command will fetch the world record on a particular bonus. You are required to specify a
`map_name` and may also specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `course`: this can be any integer between 1-255.
  - If you either don't specify this, or put in `0`, the bot will default to `1`.

If the command is successful, the resulting output should look something like this:

![bwr](https://dawn.sh/schnosebot/bwr.png)

# `/db`

This command will show you all the information that the bot has saved about your account in its
database. You may specify a `public` option that determines whether other people will be able to see
the bot's response or not.

With `public` turned off:

![db_private](https://dawn.sh/schnosebot/db_private.png)

With `public` turned on:

![db_public](https://dawn.sh/schnosebot/db_public.png)

# `/help`

This command will display a help page as well as a drop-down menu with an entry for each command. If
you click on one of the entries, it will load a help page specific to that command.

![help](https://dawn.sh/schnosebot/help.png)

![help_dropdown](https://dawn.sh/schnosebot/help_dropdown.png)

# `/invite`

This command will send a link to invite the Bot to your server.

![invite](https://dawn.sh/schnosebot/invite.png)

# `/map`

This command will fetch a bunch of useful information about a particular map. The information is a
combination of the [GlobalAPI](https://kztimerglobal.com/swagger/index.html?urls.primaryName=V2),
[n4vyn's](https://github.com/n4vyn) [KZ:GO API](https://kzgo.eu/) and my own
[SchnoseAPI](https://github.com/AlphaKeks/SchnoseAPI). If anything seems incorrect, feel free to
report it.

If the command is successful, the resulting output should look something like this:

![map](https://dawn.sh/schnosebot/map.png)

# `/maptop`

This command will fetch the top 100 (or less, if there are less than 100 completions) records on a
particular map. You are required to specify a `map_name` and may also specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.

If the command is successful, the resulting output should look something like this:

![maptop](https://dawn.sh/schnosebot/maptop.png)

# `/mode`

This command will save your mode preference in its database for later use. Since many commands have
a `mode` parameter you probably don't want to specify that over and over again. Instead you can use
this command and the bot will remember your choice in the future. You can also clear your preference
if you want to.

If the command is successful, the resulting output should look something like this:

![mode](https://dawn.sh/schnosebot/mode.png)

![mode_chosen](https://dawn.sh/schnosebot/mode_chosen.png)

# `/nocrouch`

This command will calculate a potential distance for a jump from a `max` speed and the actual
`distance` that you landed. This is a very optimistic approximation and looks like this:

```
potential_distance = actual_distance + (max_speed / 128) * 4
```

If you don't crouch at the end of your jump you are missing out on _4_ ticks of airtime. So we take
your `max` speed and dividie it by the tickrate to get the distance for each tick. We then multiply
by 4 to make up for the 4 lost ticks of airtime. All of this assumes that you didn't have any loss
on your last strafe and went perfectly straight (perfect airpath).

If the command is successful, the resulting output should look something like this:

![nocrouch_prompt](https://dawn.sh/schnosebot/nocrouch_prompt.png)

![nocrouch_result](https://dawn.sh/schnosebot/nocrouch_result.png)

# `/pb`

This command will fetch a player's personal best on a particular map. If there is a global replay
available for any of your runs, the bot will attach some links for watching it online with
[GC's replay viewer](https://github.com/GameChaos/GlobalReplays) as well as downloading the file.
You are required to specify a `map_name` and may also specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `player`: this can be any string. The bot will try its best to interpret it as something useful.
  If you want to help it with that, specify one of the following:
  - a `SteamID`, e.g. `STEAM_1:1:161178172`, `U:1:322356345` or `76561198282622073`
  - a `Mention`, e.g. `@MyBestFriend`
  - a player's name, e.g. `AlphaKeks`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a SteamID set, the command will fail. To save a mode preference in the
    database, see [`/setsteam`](commands#setsteam).

If the command is successful, the resulting output should look something like this:

![pb](https://dawn.sh/schnosebot/pb.png)

# `/profile`

This command will fetch a bunch of information about a player in a specific mode. This includes WR
count, completion % and points. The data is fetched using the
[GlobalAPI](https://kztimerglobal.com/swagger/index.html?urls.primaryName=V2),
[n4vyn's](https://github.com/n4vyn) [KZ:GO API](https://kzgo.eu/) and my own
[SchnoseAPI](https://github.com/AlphaKeks/SchnoseAPI). If anything is slightly off, I'm sorry.
Getting 100% accurate data for everything is difficult, but if you know how to improve it, feel free
to open a PR about it. You may specify the following parameters:

- `player`: this can be any string. The bot will try its best to interpret it as something useful.
  If you want to help it with that, specify one of the following:
  - a `SteamID`, e.g. `STEAM_1:1:161178172`, `U:1:322356345` or `76561198282622073`
  - a `Mention`, e.g. `@MyBestFriend`
  - a player's name, e.g. `AlphaKeks`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a SteamID set, the command will fail. To save a mode preference in the
    database, see [`/setsteam`](commands#setsteam).
- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).

If the command is successful, the resulting output should look something like this:

![profile](https://dawn.sh/schnosebot/profile.png)

# `/random`

This command will simply select a random map from the global map pool. You may specify a `tier` if
you want to.

If the command is successful, the resulting output should look something like this:

![random](https://dawn.sh/schnosebot/random.png)

# `/recent`

This command will fetch a player's most recent 10 runs (this includes non-pbs and bonus runs). If
there is a global replay available for any of your runs, the bot will attach some links for watching
it online with [GC's replay viewer](https://github.com/GameChaos/GlobalReplays) as well as
downloading the file. You may specify a `player`, which can be any string. The bot will try its best
to interpret it as something useful. If you want to help it with that, specify one of the following:
  - a `SteamID`, e.g. `STEAM_1:1:161178172`, `U:1:322356345` or `76561198282622073`
  - a `Mention`, e.g. `@MyBestFriend`
  - a player's name, e.g. `AlphaKeks`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a SteamID set, the command will fail. To save a mode preference in the
    database, see [`/setsteam`](commands#setsteam).

If the command is successful, the resulting output should look something like this:

![recent](https://dawn.sh/schnosebot/recent.png)

# `/report`

This command will open a pop-up where you can submit bug reports / suggestions for the bot (in case
you don't like GitHub issues). The information you put in there will be sent to a channel that can
be specified in the bot's config file. If you use my instance of the bot, that channel is a private
channel on my Discord server that only I and a few admins have access to.

![report_prompt](https://dawn.sh/schnosebot/report_prompt.png)

![report_result](https://dawn.sh/schnosebot/report_result.png)

# `/setsteam`

This command will save your `SteamID` in its database for later use. Since many commands have
a `player` parameter you probably don't want to specify that over and over again. Instead you can use
this command and the bot will remember your choice in the future.

If the command is successful, the resulting output should look something like this:

![setsteam_prompt](https://dawn.sh/schnosebot/setsteam_prompt.png)

![setsteam_result](https://dawn.sh/schnosebot/setsteam_result.png)

# `/top`

This command will fetch the top 100 world record holders. You may specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.

If the command is successful, the resulting output should look something like this:

![top](https://dawn.sh/schnosebot/top.png)

# `/unfinished`

This command will fetch all maps that you haven't finished yet in a particular mode. You may specify
the following parameters:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.
- `tier`: any number from 1-7
  - If you don't specify this, the bot will fetch maps for all tiers.
- `player`: this can be any string. The bot will try its best to interpret it as something useful.
  If you want to help it with that, specify one of the following:
  - a `SteamID`, e.g. `STEAM_1:1:161178172`, `U:1:322356345` or `76561198282622073`
  - a `Mention`, e.g. `@MyBestFriend`
  - a player's name, e.g. `AlphaKeks`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a SteamID set, the command will fail. To save a mode preference in the
    database, see [`/setsteam`](commands#setsteam).

If the command is successful, the resulting output should look something like this:

![unfinished](https://dawn.sh/schnosebot/unfinished.png)

# `/wr`

This command will fetch the world record on a particular map. You are required to specify a
`map_name` and may also specify the following options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
    one, or you don't have a mode preference set, the command will fail. To save a mode preference
    in the database, see [`/mode`](commands#mode).

If the command is successful, the resulting output should look something like this:

![wr](https://dawn.sh/schnosebot/wr.png)
