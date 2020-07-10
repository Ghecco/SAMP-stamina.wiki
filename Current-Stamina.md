**Note:** _The player's current stamina depends on his maximum stamina._

GetPlayerStamina(playerid)
------------ 
- Get the player's current stamina, the current stamina is an `integar`.


### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(GetPlayerStamina(playerid) == 10) SendClientMessage(playerid, -1, "you are almost exhausted.);
        return 1;
}
```

GivePlayerStamina(playerid, value)
------------ 
- Add / Subtract the player's current stamina, the `value` is an `integar`.
- If the result is 0 it will call OnPlayerStaminaOver.


### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(IsPlayerRunning(playerid)) GivePlayerStamina(playerid, -1);
        return 1;
}
```

SetPlayerStamina(playerid, value)
------------ 
- Set the player's current stamina, the `value` is an `integar`.
- If the result is 0 it will call OnPlayerStaminaOver.


### Example:
```javascript
public OnPlayerSpawn(playerid)
{
        SetPlayerStamina(playerid, GetPlayerMaxStamina(playerid));
        return 1;
}
```