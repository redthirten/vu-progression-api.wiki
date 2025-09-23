# Overview

Global Progression is a way for all servers running the [vu-progression](https://github.com/thysw95/vu-progression) mod to share player progression data with each other and keep this data synced.

This wiki page covers information regarding the ***public master server*** that will facilitate this Global Progression system for (ideally) the majority of servers running this mod.

- **If you are a server owner**, and you would like your server to be included in public Global Progression, please continue reading!
- **If you are a player**, and you play on public progression servers, more info can be found under [Player Info](#player-info).

# How to Join & Enable

To be included in public Global Progression, you first need to obtain a Global Progression *token* that is *unique* to each server you own.

> [!IMPORTANT]
> Due to this being a fairly new system, there is not currently an automated way to apply for your required token. This will hopefully be added soon.\
> \
> For now, please join the Venice Unleashed [Discord server](https://discord.gg/dpJwaVZ) and privately message **Red-Thirten** with the following info:\
> • Server owner's name (can be your name or your organization's name)\
> • (Optional) Your preferred contact method (Discord, email, etc.)\
> • Your server's GUID (can be found in the startup logs of your server, or by pressing `~` in VU after joining your server)\
> • Confirmation that you have read and understand the [Rules](#rules) below\
> \
> I will typically be able to add your server and provide you with your token same-day, so don't hesitate to reach out!

Once you have obtained your Global Progression token, go to the vu-progression mod folder on your server and open `ext/shared/config.lua`. Then, set the following:
```lua
GlobalProgression = {
    enabled = true,
    url = "URL provided with your token",
    token = "Your token",
},
```

Restart your server if it is running, and check the startup logs to ensure the mod successfully connects to the Global Progression API. If there are any issues, they will printed to the logs as well.

> [!WARNING]
> Your issued token must always be paired with the server it is associated with. This is verified via your server's GUID. Regenerating your server's VU key will change this GUID and break your API connection. Please avoid doing this! If you must, you can reach out to me with your token and new GUID, and I will update it.

# Rules

# FAQ

<details>
  <summary>Click to Reveal This Text</summary>
  This is the content that will be hidden until you click the summary above [1].
</details>

# Player Info