## Easy way

Inherit from `Waypoint` if your waypoint type doesn't stop a train

Inherit from `Station` if your waypoint type does stop a train

## Harder way

Implement `IWaypoint` and it's properties

Tips:
* return `gameObject` for `IWaypoint.gameObject` (if you're also inheriting `MonoBehaviour`)
* use `[SerializeField]` (REQUIRED) and `[HideInInspector]` attributes for the variable being used with `RailNodeIndex`;
* use the gameObject's name for the `Name` property (if you're also inheriting `MonoBehaviour`)