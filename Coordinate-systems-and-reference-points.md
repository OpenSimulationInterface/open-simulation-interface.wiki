## Coordinate systems

Currently only two coordinate systems exist.
* world frame (for all quantities which are part of groundtruth)
* sensor frame (for all quantities which are part of sensordata)

The transformation between those two is performed via

GroundTruth::vehicle::base::position & GroundTruth::vehicle::base::orientation (Position + Orientation of the vehicle)

-> GroundTruth::vehicle::relative_ego_origin (Position + Orientation of the reference point of the environment model, e.g. middle rear axis)

-> SensorData::mounting_position (Position + Orientation of the sensor reference frame)


## Reference points

All positions refer to the middle of the bounding box. This does not depend on the reference frame nor whether it is an ego vehicle.


## Example: Position vectors of vehicles

A position vector consists of two points + Orientation / coordinate system:

start point: This is the origin of the coordinate system. (i.e. sensor frame or world frame)

end point: often referred to as reference point. It is **always** the middle of the bounding box.

orientation: captured by the coordinate system. (i.e. sensor frame or world frame)
