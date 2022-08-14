How to fix:
`[CE][VehicleRespawner] (PRINode) :: Init: "ItemNode" - Failed to spawn the requested amount (0 < 125) within 375 attempts.`

Remember to setup the spawn points correctly and they are the right distance away from each other.
By default it's set to 50 to change this open up miningsystem_events.xml

Line 10:

`<distanceradius>50</distanceradius>` 
and it to what you want if you have spawns next to each other change it to 5
 `<distanceradius>5</distanceradius>`