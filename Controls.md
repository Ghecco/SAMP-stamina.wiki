Controls
IsPlayerRunning(playerid)
------------ 
- Check if the player is running, `true` if he runs, else `false`.


### Example:
```javascript
public OnPlayerUpdate(playerid)
{
        if(IsPlayerRunning(playerid)) SendClientMessage(playerid, -1, "Running");
        return 1;
}
```

IsPlayerExhausted(playerid)
------------ 

- Get the player's PVAR "Exhausted", if it is 1 return `true`, else `false`.

### Example:
```javascript
public OnPlayerText(playerid, text[]))
{
        if(IsPlayerExhausted(playerid)) SendClientMessage(playerid, -1, "You cannot speak if you are exhausted.");
        return 1;
}
```






