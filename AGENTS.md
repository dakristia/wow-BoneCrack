# Agent notes

## Names on WoW Forever

A character is a first name plus a surname, unique in the region. Never assume a name has the form `Name-Realm`, and never assume it has no realm, because the client can add a hidden internal realm such as `CAMWOWEU5Realm4PvP` or leave it out. `UnitName("player")` alone is only the first name. Don't use `Ambiguate`, and don't compare `UnitName("player")` with a sender name. The full rule is in the `wow-workspace` hub's `CLAUDE.md`, under "Names on WoW Forever".
