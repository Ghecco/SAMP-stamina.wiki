
OnPlayerStaminaOver(playerid)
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






