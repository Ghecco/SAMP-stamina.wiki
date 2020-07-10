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
- Add / Subtract the player's current stamina, the current stamina is an `integar`.
- `value` is the amount you want to add or subtract from the player's stamina.
- If the result is 0 it will call OnPlayerStaminaOver.


### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(IsPlayerRunning(playerid)) GivePlayerStamina(playerid, -1);
        return 1;
}
```