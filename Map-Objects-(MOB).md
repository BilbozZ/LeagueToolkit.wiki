# Map Objects (MOB)
|Field      |Type               |Size             |
|-----------|-------------------|-----------------|
|Header     |[Header](#header)  |16               |
|Objects    |[Object](#object)[]|ObjectCount * 108|

## Header
|Field      |Type   |Size|Notes |
|-----------|-------|----|------|
|Magic      |char[4]|4   |"OPAM"|
|Version    |uint   |4   |2     |
|ObjectCount|uint   |4   |      |
|Padding    |uint   |4   |      |

## Object
|Field    |Type                      |Size|Notes|
|---------|--------------------------|----|-----|
|Name     |char[60]                  |60  ||
|Padding  |ushort                    |2   ||
|Type     |[ObjectType](#object-type)|2   ||
|Position |float[3]                  |12  ||
|Rotation |float[3]                  |12  ||
|Scale    |float[3]                  |12  ||
|Reserved1|float[3]                  |12  ||
|Reserved2|float[3]                  |12  ||
|Padding  |uint                      |4   ||

## Object Type

|Enum : ushort|Notes|
|-------------|-----|
|Barrack Spawn|This type of object represents a point where minions spawn               |
|Nexus Spawn  |This type of object represents a point where players spawn               |
|Level Size   |This type of object represents the size of a map                         |
|Barrack      |This type of object represents an inhibtior                              |
|Nexus        |This type of object represents a nexus                                   |
|Turret       |This type of object represents a turret                                  |
|Shop         |This type of object represents a shop                                    |
|Lake         |                                                                         |
|Nav          |This type of object represents a navigation waypoint for minions         |
|Info         |This type of object represents an arbitary object which holds information|
|Level Prop   |This type of object represents a level prop                              |