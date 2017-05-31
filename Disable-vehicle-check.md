### Description
Disables completely and temporarily the script for the selected player

### Event

```lua
"nocarjack:skipThisFrame"
```
### Parameters
- `playerID` : the current playerId returned from server
- `time` : time to disable in miliseconds (1000ms = 1sec)

### Example

  ```lua
TriggerClientEvent('nocarjack:skipThisFrame', playerId, 5000) --Allows the player to enter any car for 5000 miliseconds
```