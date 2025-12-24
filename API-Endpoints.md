<a name="top"></a>
# vu-progression-api v1.0.0

External API server for collecting and providing global player progression data for Venice Unleashed&#39;s vu-progression mod. All responses and bodies are formatted as JSON.

# Table of contents

- [Index](#Index)
  - [Root](#Root)
- [Auth](#Auth)
  - [Check](#Check)
- [Players](#Players)
  - [Count Players](#Count-Players)
  - [Get Player Info](#Get-Player-Info)
  - [Get Player Progression](#Get-Player-Progression)
  - [Get Player Rounds](#Get-Player-Rounds)
  - [Set Player Progression](#Set-Player-Progression)
- [Servers](#Servers)
  - [Count Servers](#Count-Servers)
- [Rounds](#Rounds)
  - [Finalize Round](#Finalize-Round)
  - [New Round](#New-Round)

___


# <a name='Index'></a> Index

## <a name='Root'></a> Root
[Back to top](#top)

<p>Returns basic API info.</p>

```
GET /
```
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| name | `String` | <p>API Name</p> |
| description | `String` | <p>API description</p> |
| version | `String` | <p>API version</p> |
| github | `String` | <p>API Github URL</p> |
| minModVerSupported | `Object` | <p>Minimum vu-progression mod version supported by API</p> |
| minModVerSupported.Major | `Number` | <p>Major revision</p> |
| minModVerSupported.Minor | `Number` | <p>Minor revision</p> |
| minModVerSupported.Patch | `Number` | <p>Patch revision</p> |
| xpMultiplier | `Number` | <p>XP multiplier connected servers should use</p> |

# <a name='Auth'></a> Auth

## <a name='Check'></a> Check
[Back to top](#top)

<p>Allows client to check if they are an authorized server.</p>

```
GET /auth/check
```

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| success | `Boolean` | <p>Auth check passed</p> |

### Error response

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

# <a name='Players'></a> Players

## <a name='Count-Players'></a> Count Players
[Back to top](#top)

<p>Returns player count.</p>

```
GET /players
```
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| count | `Number` | <p>Number of players saved in the DB</p> |

### Error response

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

## <a name='Get-Player-Info'></a> Get Player Info
[Back to top](#top)

<p>Returns basic player info.</p>

```
GET /players/:guid
```

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| guid | `String` | <p>Player GUID (uppercase w/ dashes)</p> |
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| id | `Number` | <p>Player's API ID</p> |
| name | `String` | <p>r_PlayerName</p> |
| guid | `String` | <p>r_PlayerGuid</p> |
| created_at | `Datetime` | <p>Date &amp; time (UTC) the player was added to the DB</p> |
| last_server_id | `Number` | <p>Server API ID the player last played on</p> |

#### Success response - `Success 204`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| null |  | <p>Player GUID doesn't exist in DB</p> |

### Error response

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

## <a name='Get-Player-Progression'></a> Get Player Progression
[Back to top](#top)

<p>Returns player progression data.</p>

```
GET /players/:guid/progression
```

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| guid | `String` | <p>Player GUID (uppercase w/ dashes)</p> |

### Examples

Example usage:

```curl
curl -X GET localhost:3000/players/[player_guid]/progression \
 -H "X-API-TOKEN: [token]" \
 -H "X-SERVER-GUID: [server_guid]"
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| player_id | `Number` | <p>Player's API ID</p> |
| last_updated | `Datetime` | <p>The last date &amp; time (UTC) the player's data was updated</p> |
| kills | `Number` | <p>r_Kills</p> |
| deaths | `Number` | <p>r_Deaths</p> |
| total_level | `Number` | <p>r_PlayerLevel</p> |
| total_xp | `Number` | <p>r_PlayerCurrentXP</p> |
| assault_level | `Number` | <p>r_AssaultLevel</p> |
| assault_xp | `Number` | <p>r_AssaultCurrentXP</p> |
| engineer_level | `Number` | <p>r_EngineerLevel</p> |
| engineer_xp | `Number` | <p>r_EngineerCurrentXP</p> |
| support_level | `Number` | <p>r_SupportLevel</p> |
| support_xp | `Number` | <p>r_SupportCurrentXP</p> |
| recon_level | `Number` | <p>r_ReconLevel</p> |
| recon_xp | `Number` | <p>r_ReconCurrentXP</p> |
| weapon_progression | `String` | <p>r_WeaponProgressList</p> |
| vehicle_progression | `String` | <p>r_VehicleProgressList</p> |

#### Success response - `Success 204`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| null |  | <p>Player GUID doesn't exist in DB</p> |

### Error response

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

## <a name='Get-Player-Rounds'></a> Get Player Rounds
[Back to top](#top)

<p>Returns list of player rounds played recently, along with progression they earned that specific game.<br> Note: If a player leaves and returns to the server before the round ends, they will have more than one listing for that round.</p>

```
GET /players/:guid/rounds?limit=10&amp;offset=0
```

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| guid | `String` | <p>Player GUID (uppercase w/ dashes)</p> |

### Query Parameters

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| limit | `Number` | <p>Number of rounds to return</p>_Default value: 10_<br>_Size range: 1-100_<br> |
| offset | `Number` | <p>Number of latest rounds to skip (useful for pagination)</p>_Default value: 0_<br>_Size range: >= 0_<br> |
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| rounds | `Object[]` | <p>List of rounds, sorted from newest to oldest</p> |
| rounds.server_name | `String` | <p>The name of the server when/where this round was played</p> |
| rounds.gamemode | `String` | <p>Gamemode name of the round</p> |
| rounds.map | `String` | <p>The name of the map the round was played on</p> |
| rounds.winning_team_id | `Number` | <p>The TeamId of the winning team</p> |
| rounds.id | `Number` | <p>Player round API ID</p> |
| rounds.player_id | `Number` | <p>Player API ID</p> |
| rounds.server_round_id | `Number` | <p>Server round API ID</p> |
| rounds.team_id | `Number` | <p>TeamId of the team this player was on</p> |
| rounds.squad_id | `Number` | <p>The ID of the squad this player was in</p> |
| rounds.saved_at | `Datetime` | <p>Date &amp; time (UTC) the data was saved</p> |
| rounds.kills | `Number` | <p>Kills earned this game</p> |
| rounds.deaths | `Number` | <p>Deaths earned this game</p> |
| rounds.total_level | `Number` | <p>General levels earned this game</p> |
| rounds.total_xp | `Number` | <p>Total XP earned this game</p> |
| rounds.assault_level | `Number` | <p>Assault levels earned this game</p> |
| rounds.assault_xp | `Number` | <p>Assault XP earned this game</p> |
| rounds.engineer_level | `Number` | <p>Engineer levels earned this game</p> |
| rounds.engineer_xp | `Number` | <p>Engineer XP earned this game</p> |
| rounds.support_level | `Number` | <p>Support levels earned this game</p> |
| rounds.support_xp | `Number` | <p>Support XP earned this game</p> |
| rounds.recon_level | `Number` | <p>Recon levels earned this game</p> |
| rounds.recon_xp | `Number` | <p>Recon XP earned this game</p> |
| rounds.weapon_progression | `String` | <p>Weapon progress as of the end of the game</p> |
| rounds.vehicle_progression | `String` | <p>Vehicle progress as of the end of the game</p> |

#### Success response - `Success 204`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| null |  | <p>Player GUID doesn't exist in DB</p> |

### Error response

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

## <a name='Set-Player-Progression'></a> Set Player Progression
[Back to top](#top)

<p>Updates player progression data (if newer than existing data) and last played server ID. Creates a new player if one does not exist yet for the given GUID. Creates a new save log.</p>

```
POST /players/:guid/progression
```

### Headers - `Content`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| Content-Type | `String` | <p><code>application/json</code></p> |

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| guid | `String` | <p>Player GUID (uppercase w/ dashes)</p> |

### Request Body

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| name | `String` | <p>r_PlayerName</p> |
| server_round_id | `Number` | <p>Server round API ID</p> |
| team_id | `Number` | <p>TeamId of the team this player was on</p> |
| squad_id | `Number` | <p>The ID of the squad this player was in</p> |
| kills | `Number` | <p>r_Kills</p> |
| deaths | `Number` | <p>r_Deaths</p> |
| total_level | `Number` | <p>r_PlayerLevel</p> |
| total_xp | `Number` | <p>r_PlayerCurrentXP</p> |
| assault_level | `Number` | <p>r_AssaultLevel</p> |
| assault_xp | `Number` | <p>r_AssaultCurrentXP</p> |
| engineer_level | `Number` | <p>r_EngineerLevel</p> |
| engineer_xp | `Number` | <p>r_EngineerCurrentXP</p> |
| support_level | `Number` | <p>r_SupportLevel</p> |
| support_xp | `Number` | <p>r_SupportCurrentXP</p> |
| recon_level | `Number` | <p>r_ReconLevel</p> |
| recon_xp | `Number` | <p>r_ReconCurrentXP</p> |
| weapon_progression | `String` | <p>r_WeaponProgressList</p> |
| vehicle_progression | `String` | <p>r_VehicleProgressList</p> |

### Examples

Example usage:

```curl
curl -X POST localhost:3000/players/[player_guid]/progression \
    -H "Content-Type: application/json" \
    -H "X-API-TOKEN: [token]" \
    -H "X-SERVER-GUID: [server_guid]" \
    -d '{
            "name": "Test",
            "server_round_id": 1,
            "team_id": 1,
            "squad_id": 1,
            "kills": 1,
            "deaths": 2,
            "total_level": 3,
            "total_xp": 4,
            "assault_level": 5,
            "assault_xp": 6,
            "engineer_level": 7,
            "engineer_xp": 8,
            "support_level": 9,
            "support_xp": 10,
            "recon_level": 11,
            "recon_xp": 12,
            "weapon_progression": "M16A4,5",
            "vehicle_progression": "Jets,101"
        }'
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| id | `Number` | <p>Existing player's API ID</p> |

#### Success response - `Success 201`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| id | `Number` | <p>New player's API ID</p> |

#### Success response - `Success 204`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| null |  | <p>Player GUID doesn't exist in DB</p> |

### Error response

#### Error response - `Error 409`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Outdated progression data</p> |

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

#### Error response - `Error 400`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing or invalid body JSON data</p> |

# <a name='Servers'></a> Servers

## <a name='Count-Servers'></a> Count Servers
[Back to top](#top)

<p>Returns server count.</p>

```
GET /servers
```
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| count | `Number` | <p>Number of registered VU servers</p> |

### Error response

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

# <a name='Rounds'></a> Rounds

## <a name='Finalize-Round'></a> Finalize Round
[Back to top](#top)

<p>To be called when a round is finished and final round data needs to be patched in. Should only be called by the server that created the round, and can only be called once per round.</p>

```
PATCH /rounds/:id
```

### Headers - `Content`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| Content-Type | `String` | <p><code>application/json</code></p> |

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Parameters - `Parameter`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| id | `Number` | <p>Round API ID</p> |

### Request Body

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| num_players | `Number` | <p>The number of connected players when the round ended</p> |
| winning_team_id | `Number` | <p>The winning TeamID</p> |
| duration | `Number` | <p>The duration of the round in seconds</p> |
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| success | `Boolean` | <p>Round was successfully finalized</p> |

### Error response

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>You cannot finalize a round you did not create</p> |

#### Error response - `Error 423`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Round has already been finalized</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 404`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Round not found</p> |

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

#### Error response - `Error 400`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing or invalid body JSON data</p> |

## <a name='New-Round'></a> New Round
[Back to top](#top)

<p>Creates a new server round for the calling server</p>

```
POST /rounds
```

### Headers - `Content`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| Content-Type | `String` | <p><code>application/json</code></p> |

### Headers - `Auth`

| Name    | Type      | Description                          |
|---------|-----------|--------------------------------------|
| X-API-TOKEN | `String` | <p>[Required] API Token</p> |
| X-SERVER-GUID | `String` | <p>[Required] Server GUID</p> |

### Request Body

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| server_name | `String` | <p>The name of the server</p> |
| gamemode | `String` | <p>The name of the gamemode</p> |
| map | `String` | <p>The name of the map</p> |
### Success response

#### Success response - `Success 201`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| id | `Number` | <p>New round's API ID</p> |

### Error response

#### Error response - `Error 500`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Database error</p> |

#### Error response - `Error 401`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing required auth headers</p> |

#### Error response - `Error 403`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>API token denied</p> |

#### Error response - `Error 400`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing or invalid body JSON data</p> |

