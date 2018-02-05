# World Geometry (WGEO)
|Field          |Type                               |Size                                                      |Notes|
|---------------|-----------------------------------|----------------------------------------------------------|-----|
|Header         |[Header](#header)                  |16                                                        |     |
|Meshes         |[Mesh](#mesh)[MeshCount]           |372 + (VertexCount * 20 + IndexCount * (2 or 4)) * MeshCount|   |
|Bucket Geometry|[Bucket Geometry](#bucket-geometry)|44 + (VertexCount * 12) + (IndexCount * 2) + ((BucketsPerSide * BucketsPerSide * 20)) |Present only in V5|

## Header
|Field     |Type   |Size  |Notes                                                                             |
|----------|-------|------|----------------------------------------------------------------------------------|
|Magic     |char[4]|4     |"WGEO"                                                                            |
|Version   |uint   |4     |3, 4 or 5                                                                            |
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
|Index Count    |uint                             |4                    |Index count of this mesh. ![](https://i.imgur.com/VSj8Z4M.png)If Index Count is <= 65536 then indices are `ushort`, otherwise they are `uint`.|
|Vertices       |List<[Vertex](#vertex)>          |Vertex Count * 20    |                                            |
|Indices        |ushort[] or uint[]               |Index Count * 2 or 4 |                                            |

## Vertex
|Field   |Type    |Size|
|--------|--------|----|
|Position|float[3]|12  |
|UV      |float[2]|8   |

## Bucket Geometry
|Field           |Type                                             |Size                               |Notes|
|----------------|-------------------------------------------------|-----------------------------------|-----|
|MinX            |float                                            |4                                  |Min X coordinate of the Bounding Box of this bucket geometry|
|MinZ            |float                                            |4                                  |Min Z coordinate of the Bounding Box of this bucket geometry|   
|MaxX            |float                                            |4                                  |Max X coordinate of the Bounding Box of this bucket geometry|   
|MaxZ            |float                                            |4                                  |Max Z coordinate of the Bounding Box of this bucket geometry|   
|CenterX         |float                                            |4                                  |X coordinate of the center of this bucket geometry                 | 
|CenterZ         |float                                            |4                                  |Y coordinate of the center of this bucket geometry                 |   
|MinY            |float                                            |4                                  |Min Y coordinate of the Bounding Box of this bucket geometry|  
|MaxY            |float                                            |4                                  |Max Y coordinate of the Bounding Box of this bucket geometry|   
|Buckets Per Side|uint                                             |4                                  |Bucket Grid resolution                                            |   
|Vertex Count    |uint                                             |4                                  |Vertex Count of this Bucket geometry                               |   
|Index Count     |uint                                             |4                                  |Index Count of this Bucket geometry                                  |
|Vertices        |List<float[3]>                                   |Vertex Count * 12                  |Vertices of this Bucket geometry                                  |
|Indices         |ushort[]                                         |Index Count * 2                    |Indices of this geometry                                         |
|Bucket Grid     |[Bucket](#bucket)[BucketsPerSide][BucketsPerSide]|Buckets Per Side * Buckets Per Side|Bucket Grid which contains bucket data|

## Bucket
|Field                  |Type  |Size|
|-----------------------|------|----|
|Max Stick Out X        |float |4   |
|Max Stick Out Y        |float |4   |
|Start Index            |uint  |4   |
|Base Vertex            |uint  |4   |
|Inside Face Count      |ushort|2   |
|Sticking Out Face Count|ushort|2   |



