# Overview

- [/apistatus](commands#apistatus)
- [/bmaptop](commands#bmaptop)
- [/bpb]()
- [/btop]()
- [/bwr]()
- [/db]()
- [/help]()
- [/map]()
- [/maptop]()
- [/mode]()
- [/nocrouch]()
- [/pb]()
- [/random]()
- [/recent]()
- [/report]()
- [/setsteam]()
- [/top]()
- [/unfinished]()
- [/wr]()

# `/apistatus`

This command will give you some information about the [GlobalAPI]()'s current status. It uses
[this website](https://health.global-api.com/endpoints/_globalapi) for fetching that information
and displays different messages depending on the current stats. If everything is fine, it should
look something like this:

![apistatus](https://dawn.sh/schnosebot/apistatus.png)

# `/bmaptop`

This command will fetch the top 100 (or less, if there are less than 100 completions) records on a
particular bonus. You are required to specify a `map_name` and may also specify the following
options:

- `mode`: `KZTimer` / `SimpleKZ` / `Vanilla`
  - If you don't specify this, the bot will search the database for your UserID. If it can't find
	one, the command will fail. To save a mode preference in the database, see
	[`/mode`](commands#mode).
- `runtype`: `TP` / `PRO`
  - If you don't specify this, the bot will default to `PRO`.
- `course`: this can be any integer between 1-255.
  - If you either don't specify this, or put in `0`, the bot will default to `1`.

If the command is successful, the resulting output should look something like this:

![bmaptop](https://dawn.sh/schnosebot/bmaptop.png)
