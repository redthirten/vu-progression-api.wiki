# 📖 Overview

Global Progression is a way for all servers running the [vu-progression](https://github.com/thysw95/vu-progression) mod to share player progression data with each other and keep this data synced.

This wiki page covers information regarding the ***public master server*** that will facilitate this Global Progression system for (ideally) the majority of servers running this mod.

- **If you are a server owner**, and you would like your server to be included in public Global Progression, please continue reading!
- **If you are a player**, and you play on public progression servers, more info can be found under [Player Info](#-player-info).

# 🔑 How to Join & Enable

To have your server included in public Global Progression, you first need to obtain a Global Progression *token* that is *unique* to each server you own.

> [!IMPORTANT]
> Due to this being a fairly new system, there is not currently an automated way to apply for your required token. This will hopefully be added soon.\
> \
> For now, please join the Venice Unleashed [Discord server](https://discord.gg/dpJwaVZ) and privately message **Red-Thirten** (`red_thirten`) with the following info:\
> • Server owner's name (can be your name or your organization's name)\
> • (Optional) Your preferred contact method (Discord, email, etc.)\
> • Your server's GUID (can be found in the startup logs of your server, or by pressing `~` in VU after joining your server)\
> • Confirmation that you have read and understand the [Rules](#-rules) below\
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

If you would like to advertise that your server supports Global Progression in the server list, open `mod.json` and change the "Tags" line to this:
```json
"Tags": ["global-progression"]
```

Restart your server if it is running, and check the startup logs to ensure the mod successfully connects to the Global Progression API. If there are any issues, they will printed to the logs as well.

> [!WARNING]
> Your issued token must always be paired with the server it is associated with. This is verified via your server's GUID. Regenerating your server's VU key may change this GUID and break your API connection. Please avoid doing this! If you must, you can reach out to me with your token and new GUID, and I will update it.

# 📜 Rules

If you are provided a Global Progression token, this means your server is a *trusted server* and is expected to abide by the following rules.

These rules exist solely to protect the integrity of player progression data, ensuring fairness and consistency across the servers they play on. Having your server included in public Global Progression is a privilege, and access can be permanently revoked at any time if these rules are not followed. Luckily, these rules are not hard to follow 😉

1. **Do not** modify the vu-progression mod's code **in any way** (except config files; see [FAQ](#-faq) for details).
2. **Do not** modify your `mod.db` file.
3. **Do not** attempt to manually modify the progression data of any player in the Global Progression database in any way.
4. If you are running **fun-bots** on your server, do not adjust their difficulty in a way that would allow players to earn a higher than average score (if unsure, the default settings of fun-bots are safe).
5. For the time being, please do not share the Global Progression URL endpoint with anyone. I would like to reduce the chances of it being attacked by any bad actors in the community.

> [!NOTE]
> Unless leaderboards are introduced in the future, this mod is purely for players to have fun earning/unlocking gear. Therefore, if a player wants to cheat and boost their own score, that's their own prerogative, and we will not be policing it.

# ❓ FAQ

<details>
  <summary>Progression is too slow/grindy. Can I increase XP gain on my server?</summary>

> No, but this issue can still be solved! Instead of increasing XP gain, you can just make things easier to unlock by lowering the XP/kill requirements in the progression configs located at `ext/shared/Progression/` (this will not break the rules). We do not care if gear unlocks at lower XP values on your server (though you may want to make your players aware of this in your server title). We just want to ensure XP & kills are *earned* consistently from server to server so the data in the database is normalized.
</details>

<details>
  <summary>Will all my players' existing local progression on my server be reset if I join Global Progression?</summary>

> No! (sort of) If a player joins your server and they do not have a record in the Global Progression database, the mod will default to loading their progression that is local to your server. Subsequently, when their progression is saved, it will be added to the Global Progression database. However, if a player joins your server and their Global Progression data is farther ahead than your local progression data, your local data for that player will be discarded in favor of the more progressed data.
</details>

<details>
  <summary>What happens if the public master server goes down?</summary>

> The master server may go down from time to time for maintenance or other reasons. If this happens, players who join your server will not be able to load their Global Progression data directly. <b>However</b>, the mod will default to loading local progression data (located on your server) for that player, which will be up-to-date relative to when they joined your server last.\
For example, let's say a player joins Server A and leaves with 100 XP. Then, they join Server B and leave with 200 XP. If the master server goes down and they join Server A again, they will only have 100 XP. When the outage is over, the server with the highest local XP for that player will be saved to Global Progression, but only if the player rejoins that specific server.\
\
I will try to reach out to server owners via their preferred contact method with notice of any significant planned downtime.
</details>

<details>
  <summary>Will I lose access to my players' progression data if I were to lose access to Global Progression?</summary>

> No. Progression data is saved to both Global Progression and your server's local database simultaneously in an effort to have a backup plan against outages. If access is lost, the mod is able to continue working normally with existing player data that is local to the server, but it would not be able to sync data of a player who plays on servers other than your own.
</details>

<details>
  <summary>Who has access to the player progression data?</summary>

> Only trusted server owners who have been vetted may read and write progression data. Currently, the only data that is public facing to read is the number of servers and players participating in Global Progression.
</details>

<details>
  <summary>Can we have special events (like double XP weekends)?</summary>

> Sure! While nothing is planned at the moment, this is certainly possible. However, we should probably get all server owners on board with this idea and agree on the best time to do this since it would affect all servers globally.
</details>

<details>
  <summary>Would it be possible for a website or bot to display the global progression data?</summary>

> Yes. While a website or bot has not been made yet, I would love to see one developed! It would simply access the master server's API just like the mod does. If you would like to develop something like this, please feel free to reach out for details.
</details>

<details>
  <summary>Am I allowed to host my own private Global Progression master server?</summary>

> Yes, you may, but ideally, it would benefit players most if they had the freedom to join any server with progression and pick up where they left off. This is only possible if there is one collection of progression data.
</details>

# 👤 Player Info

If you would like your Global Progression reset, or if you have an issue with your progression, please join the Venice Unleashed [Discord server](https://discord.gg/dpJwaVZ) and privately message **Red-Thirten** (`red_thirten`) with your screen name and proof of account ownership. Hopefully this can somehow be more automated in the future.

> [!NOTE]
> The only thing that is guaranteed to be consistent from server to server is your XP, kills, and vehicle score. Requirements for unlocks ***may be changed by server owners***, meaning you may have a piece of gear unlocked on one server but not the other.