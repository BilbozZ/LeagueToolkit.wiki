# World Geometry (WGEO)


## Header
|Field     |Type   |Size  |Notes                                                                             |
|----------|-------|------|----------------------------------------------------------------------------------|
|Magic     |char[4]|4     |"WGEO"                                                                            |
|Version   |uint   |4     |4 or 5                                                                            |
|Mesh Count|uint   |4     |Mesh count of the whole world geometry                                            |
|Face Count|uint   |4     |Face count of the whole world geometry (Should be the sum of all mesh index counts divided by  3)|

## Mesh
|Field          |Type                             |Size                 |Notes                      
|----------     |---------------------------------|---------------------|--------------------------------------------|
|Texture        |char[260]                        |260                  |Path to a texture file                      |
|Material       |char[64]                         |64                   |Material name of this mesh. The string that gets read from the file needs to be cleaned up in the following way: Remove all non-ASCII characters before the first ASCII character, keep all the ASCII characters until the next non-ASCII character and then delete the rest.          |
|Bounding Sphere|Position: float[3], Radius: float|16                   |Bounding Sphere of this mesh                |
|Bounding Box   |Min: float[3], Max: float[3]     |24                   |Bounding Box of this mesh                   |
|Vertex Count   |uint                             |4                    |Vertex count of this mesh                   |
|Index Count    |uint                             |4                    |Index count of this mesh. ![](https://i.imgur.com/BokzSLB.png) If Index Count is <= 65536 then indices are ushort, otherwise they are uint.    |
|Vertices       |List<[Vertex](#vertex)>          |Vertex Count * 20    |                                            |
|Indices        |uint[]                           |Index Count * 2 or 4 |                                            |

## Vertex
|Field   |Type    |Size|
|--------|--------|----|
|Position|float[3]|12  |
|UV      |float[2]|8   |

## Bucket Geometry
|Field|Type|Size|Notes|
|-----|----|----|-----|
|     |    |    |     |

