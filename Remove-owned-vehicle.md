### Description
Removes an owned vehicle from his vehicle list. This will make the vehicule unavailable again and deletable by the game memory. This event must be only used if the player needs to remove special vehicules.

### Event
 ```lua
 "nocarjack:removeOwnedVehicle"
```
### Parameters
- `playerID` : the current playerId returned from server
- `vehicleNetworkID` : the current vehicle network ID

### Example
 ```lua
   if myPlayerSoldhisCar == true --pseudo code
   vehNetworkId = GetNetworkIdFromEntity(soldVehicle) --get our networkID 
   TriggerClientEvent('nocarjack:removeOwnedVehicle', playerId, vehNetworkId) --Send the networkID to the player
end
```