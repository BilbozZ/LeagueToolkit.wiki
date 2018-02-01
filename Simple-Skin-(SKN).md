# Simple Skin
|Field                             |Type                 |Notes|
|-------------                     |----                 |-----|
|[Header](#header)                 |[Header](#header)    |     |
|[Submesh](#submesh) * SubmeshCount|[Submesh[]](#submesh)|     |
|[Metadata](#metadata)             |[Metadata](#metadata)|     |
|ushort * IndexCount               |ushort[]             |     |
|float[3] * VertexCount            |float[3][]           |     |
|Unknown1                          |uint[2] or ulong     |     |
|Unknown2                          |float or uint        |     |
## Header
|Field        |Type|Size|Notes                           |
|-------------|----|----|--------------------------------|
|Magic        |uint|4   |0x00112233                      |
|Version      |uint|4   |0x1000, 0x1001, 0x1002, 0x1004  |
|Submesh Count|uint|4   |Submesh count of the whole model|

## Submesh
|Field       |Type    |Size|Notes                                       |
|------------|--------|----|--------------------------------------------|
|Name        |char[64]|64  |Name of this Submesh                        |
|Start Vertex|uint    |4   |Index of the starting vertex of this Submesh|
|Vertex Count|uint    |4   |Vertex count of this Submesh                |
|Start Index |uint    |4   |Index of the starting index of this Submesh |
|Index Count |uint    |4   |Index count of this Submesh                 |

## Metadata
|Field           |Type                             |Size|Notes           |
|----------------|---------------------------------|----|----------------|
|Unknown         |uint                             |4   |Isn't used for anything (V4 only)|
|Index Count     |uint                             |4   |Index count of the whole model
|Vertex Count    |uint                             |4   |Vertex count of the whole model
|Vertex Size     |uint                             |4   |Size of the [Vertex](#vertex) structure(V4 only)|
|Contains Tangent|uint bool                        |4   |Whether the [Vertex](#vertex) structure contains a Tangent(V4 only)|
|Bounding Box    |Min: float[3], Max: float[3]     |24  |Bounding Box of the whole model(V4 only)|
|Bounding Sphere |Position: float[3], Radius: float|16  |Bounding Sphere of the whole model(V4 only)|

## Vertex
|Field       |Type    |Size|Notes                           |
|------------|--------|----|--------------------------------|
|Position    |float[3]|12  |Position of this Vertex         |
|Bone Indices|byte[4] |4   |ID's of the bone influences     |
|Bone Weights|float[4]|16  |Weights of the bone influences  |
|Normal      |float[3]|12  |Normal of this Vertex           |
|UV          |float[2]|8   |UV of this Vertex               |
|Tangent     |byte[4] |4   |Tangent of this Vertex (V4 and ContainsTangent only)|