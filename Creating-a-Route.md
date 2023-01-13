1. Create a GameObject for each station and add:
    * `Station`

2. If there are multiple routes between stations and need more control how the train goes between them, create a GameObject and add:
    * `Waypoint`

    Trains will slow down and stop at stations even if the wait time is 0<br>
    Use a waypoint to go straight past a stop<br>

    Waypoints and stations draw a line to where on the track they are<br>
    Waypoints and stations connect to anchors on the track, if there is no anchor where the waypoint/station needs to be, split the track at that position

3. Create a new routing table by right-clicking assets and clicking: `Create > MrWhimble > Routing Table`

4. Click the `+` button to add a new waypoint/station

5. Select to waypoint/station for the dropdown next to name

6. Repeat steps 3 and 4 until all required waypoints/station have been added

7. If the route is going the wrong way, change the side

8. Assign the leave condition of the stations
    * if the leave condition is `After Time` then the train will wait for that amount of time before going
    * if the leave condition is `After Event` then the train only leaves once the `Go()` method is called on the lead bogie

9. Assign the routing table to the lead bogie

### Check the console if the route does not yield a loop