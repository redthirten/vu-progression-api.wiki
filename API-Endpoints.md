<a name="top"></a>
# vu-progression-api v0.1.2

External API server for collecting and providing global player progression data for Venice Unleashed&#39;s vu-progression mod. All responses and bodies are formatted as JSON.

# Table of contents

- [Index](#Index)
  - [Root](#Root)
- [Auth](#Auth)
  - [Check](#Check)
- [Players](#Players)
  - [Count Players](#Count-Players)
  - [Get Player](#Get-Player)
  - [Update Player](#Update-Player)
- [Servers](#Servers)
  - [Count Servers](#Count-Servers)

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

## <a name='Get-Player'></a> Get Player
[Back to top](#top)

<p>Returns player progression data.</p>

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

### Examples

Example usage:

```curl
curl -X POST localhost:3000/players/[guid] \
 -H "X-API-TOKEN: [token]" \
 -H "X-SERVER-GUID: [server_guid]"
```

### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| name | `String` | <p>r_PlayerName</p> |
| guid | `String` | <p>r_PlayerGuid</p> |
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

## <a name='Update-Player'></a> Update Player
[Back to top](#top)

<p>Updates player progression data (if new), or inserts new player if missing.</p>

```
POST /players/:guid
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
### Success response

#### Success response - `Success 200`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| success | `Boolean` | <p>Player data was successfully updated</p> |
| newPlayer | `Boolean` | <p>Data was added to the DB as a new player</p> |

### Error response

#### Error response - `Error 400`

| Name     | Type       | Description                           |
|----------|------------|---------------------------------------|
| error | `String` | <p>Missing or outdated body JSON data</p> |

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

