Add an owned vehicle 
---
### Description
Adds an owned vehicle that won't be locked for the player.
This event must be only used if the player needs special vehicules.
If you are using Garages/Owned vehicles script, it is recommended to add vehicles when the player finished connecting.

### Event
 ```lua
 "nocarjack:addOwnedVehicle"
```
### Parameters
- `playerID` : the current playerId returned from server
- `vehicleNetworkID` : the current vehicle network ID

### Example
 ```lua
if PlayerBoughtThisCar(playerId, "alpha", 25000) == true --pseudo code
   thisVehicle = CreateVehicle("alpha") --pseudo code
   SetEntityAsMissionEntity(thisVehicle, true, true) --this is mandatory in order to retrieve the network ID
   vehNetworkId = GetNetworkIdFromEntity(thisVehicle) --get our networkID because the vehicle is now persistent
   TriggerClientEvent('nocarjack:addOwnedVehicle', playerId, vehNetworkId) --Send the networkID to the player
end
```

:information_source: It is important to set your entity as a `MISSION_ENTITY`, otherwise the network ID will always be 0. 

:information_source: Entities that are not marked as `MISSION_ENTITY` can disappear from the client and server at any time.
  
Remove an owned vehicle 
---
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

Disable vehicle check 
---