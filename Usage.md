:warning: **It is highly recommended to perform tests on a dev server before trying to apply it on a public-opened server.**

### General information
A vehicle can only be stolen if the current player's random luck is greater than 90%.
The player's last driven vehicle is always saved, so you don't have to trigger events all the time.

To skip a vehicle check for a player, you must trigger an event called ```nocarjack:skipThisFrame``` with the specified _player ID_. This will make him able to enter any car for _x miliseconds_, so make sure to check server-side if your player is near the car you want him to enter!

### Code in action
**Example (server.lua) :** 

- A random player (ID : 45) can not enter police cars or steal cars without having a luck greater than 90%
- A police player (ID : 25) should be able to enter police cars at any time
```lua
if CheckIfNearCar(25, policecar) == true --pseudo code
   TriggerClientEvent('nocarjack:skipThisFrame', 25, 3500) --This will allow ID 25 to enter any car for 3.5seconds
end
```
:information_source: The event must be registered and added as a handler (`RegisterServerEvent` and `AddEventHandler`)

**Another example :**

- A legit player (ID : 2) bought a new car in a vehicle shop, he should be able to enter it for the first time
```lua
if PlayerBoughtThisCar(2, "alpha", 25000) == true --pseudo code
   TriggerClientEvent('nocarjack:skipThisFrame', 2, 10000) --This will allow ID 2 to enter his car for 10 seconds
end
```

And voila, it's up to you to decide who has the right to steal cars or not.
