Database schema and descriptions

# participants
## Participants

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| matchId, String | R | Match ID | 
| participants, Array of _participant_ | R | List of participants |

### participant

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| participantId, Integer | R | participant ID, integer 1-10 | 
| name, String | R | name of participant |

# timeline.gold
## Gold Timeline

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| name..., Array of Integer | R | Each participant in the match will have its name as a key, list of gold values for this participant, index equals minutes into game |
| blue, Array of Integer | R | List of gold values for blue team, index equals minutes into game |
| red, Array of Integer | R | List of gold values for red team, index equals minutes into game |
| blue_delta, Array of Integer | R | List of gold values difference of blue team versus red team, index equals minutes into game |

# timeline.objectives
## Objectives Timeline

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| elites, Array of _elite_ | R | List of elites killed data |
| structures, Array of _structure_ | R | List of structures killed data |

### elites

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| killerId, Integer | R | ID of player that performed last hit |
| timestamp, Integer | R | Milliseconds from start of match |
| position, _position_ | O | Position of event |
| type, String constant | O | "ELITE_MONSTER_KILL" |
| monsterType, String ENUM | R | Type of monster in ["DRAGON", "RIFTHERALD", "BARON_NASHOR" |
| monsterSubType, String ENUM | C | Only for monsterType **DRAGON** in ["FIRE_DRAGON", "WATER_DRAGON", "EARTH_DRAGON", "AIR_DRAGON", "ELDER_DRAGON"] |

### position
| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| x, Integer | R | x-position of event |
| y, Integer | R | y-position of event |

### structures

| Parameter | R/O/C | Description |
| --------- | ----- | ----------- |
| killerId, Integer | R | ID of player that performed last hit |
| teamId, Integer | R | Team ID of structure owner |
| timestamp, Integer | R | Milliseconds from start of match |
| position, _position_ | O | Position of event |
| type, String constant | O | "BUILDING_KILL" |
| buildingType, String ENUM | R | Type of building in ["TOWER_BUILDING", "INHIBITOR_BUILDING"] |
| towerType, String ENUM | R | Tower type in ["OUTER_TURRET", "INNER_TURRET", "BASE_TURRET", "NEXUS_TURRET", "UNDEFINED_TURRET"] |
| laneType, String ENUM | R | Lane of building in ["MID_LANE", "BOT_LANE", "TOP_LANE"]
| assistingParticipantIds, Array of Integer | O | Assisting participant IDs |
