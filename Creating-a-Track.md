1. Create a GameObject and add:
    * `RailwayManager`
    * `RailwayMeshManager` (if you want to generate a visible mesh)
    * `RailwayNetworkBehaviour` (if you want to have an object go around the track)

2. Create a new rail path by right-clicking assets and clicking: `Create > MrWhimble > Rail Path Data`

3. Drag the new rail path into the `RailwayManager` script

4. Create a new curve by clicking "Create New Curve"

5. build your track:
    Controls:
    * (MoveAdd):
        * click on a point to move it
        * shift-click on a point to select it and bring up the position gizmo for more precise movement
        * ctrl-click and drag on a point to create a new point from it (only anchor points)
        * drag an anchor point close to another anchor point to combine them
    * (Split):
        * shift-click to split the curve where the line connects to
    * (Remove):
        * shift-click on a point to remove it (and curves connecting to it) (only anchor points)
    
    Tips:
    * to set the roll of a point, select it and change the Z-axis in the inspector
    * use the constraints to lock the axis of a point will moving it
    * if a control point is on the wrong side, select it and change `flipped`

### Tracks save whenever the `RailwayManager` is closed!!!