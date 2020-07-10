OnPlayerStaminaOver(playerid)  `Callback`
------------ 

- called when the player's current stamina reaches 0.

### Example:
```javascript
public OnPlayerStaminaOver(playerid)
{
        SetPlayerExhausted(playerid, true);
        return 1;
}
```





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

SetPlayerExhausted(playerid, bool:Exhausted)
------------ 
- Set the player's PVAR "Exhausted".
- If it is true, the player will do a recovery animation, time is defined by: `	#define STAMINA_DEFAULT_RECOVERYTIME    (4000)`

### Example:
```javascript
public OnPlayerText(playerid, text[]))
{
        if(IsPlayerExhausted(playerid)) SendClientMessage(playerid, -1, "You cannot speak if you are exhausted.");
        return 1;
}
```






