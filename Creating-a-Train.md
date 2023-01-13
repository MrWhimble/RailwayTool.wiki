1. Create a GameObject for each point of contact with the track and add:
    * `Bogie`

    This will follow the track.<br>
    If the object you want to follow the track only has one point of contact with the track (such as a minecart), still add this script

2. Assign `networkBehaviour` in the `Bogie` script

3. Create a GameObject for each locomotive/carriage/railcar/wagon and add:
    * `Train`

4. Position the GameObjects with the `Bogie` script so they are spaced the same distance they would be on the track

5. Assign the GameObjects with the `Bogie` script to `startBogie` and `endBogie` in the GameObjects with the Train script

6. Assign the GameObject with the `Bogie` script to `leader` in the GameObject with the Bogie script after it (so a bogie points to the one before it).

7. Assign `maxSpeed` and `acceleration` in the front GameObject with the `Bogie` script

8. If the train follows a set route, assign a RoutingTable Object to `routingTable`

When Play is clicked, the train should snap to the track and go to the next waypoint or a random part of the track