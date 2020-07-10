GivePlayerSprintVelocity(playerid, Float:value)
------------ 
- Multiply / divide the player's sprint speed, the player's sprint speed is a `float`.
- Above 2.0 you will get a bad result for RPs.

### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(IsPlayerRunning(playerid)) GivePlayerSprintVelocity(playerid, -1.0);
        return 1;
}
```


GetPlayerSprintVelocity(playerid)
------------ 
- Get the player's sprint velocity, the player's sprint speed is a `float`.
- 0 is default `value`.

### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(IsPlayerRunning(playerid)) GivePlayerSprintVelocity(playerid, GetPlayerSprintVelocity(playerid);
        return 1;
}
```