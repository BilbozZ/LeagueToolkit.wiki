# Skeleton (SKL) (Version 0)

|Field                |Type                                 |Notes|
|---------------------|-------------------------------------|-----|
|[Header](#header)    |[Header](#header)                    |     |
|Bones                |[Bones[Bone count]](#bone)           |     |
|Bone indices         |[Bone indices[Bone count]](#index)   |     |
|Bone influences      |ushort[Influence count]              |Index = influence id; Value = bone id; Corresponds to the bone influences in the skn vertices|
|Padding              |byte[0] or byte[2]                   |This aligns the following block to always start at a multiple of four|
|Unknown1             |uint[1]                              |     |
|Unknown2             |uint[1]                              |     |
|Bone names           |string[Bone count]                   |Strings are aligned to always start at a multiple of four|

## Header

|Field                 |Type    |Size|Notes                           |
|----------------------|--------|----|--------------------------------|
|File size             |uint    |4   |                                |
|SkeletonMagic         |uint    |4   |0x22FD4FC3                      |
|Version               |uint    |4   |0x00000000                      |
|Zero                  |ushort  |2   |0x00                            |
|Bone count            |ushort  |2   |                                |
|Influence count       |uint    |4   |                                |
|Bones offset          |uint    |4   |                                |
|Bone indices offset   |uint    |4   |                                |
|Bone influences offset|uint    |4   |                                |
|Unknown1 offset       |uint    |4   |                                |
|Unknown2 offset       |uint    |4   |                                |
|Bone names offset     |uint    |4   |                                |
|Padding               |byte[20]|20  |0xFFFF...                       |

## Bone

|Field                     |Type    |Size|Notes                                       |
|--------------------------|--------|----|--------------------------------------------|
|Zero                      |ushort  |2   |0x0000                                      |
|Bone id                   |ushort  |2   |                                            |
|Parent bone id            |ushort  |2   |0xFF means no parent                        |
|Unknown                   |ushort  |2   |                                            |
|Name hash                 |uint    |4   |Hash of the bone's name                     |
|Unknown                   |uint    |4   |Always 0x40066666                           |
|Local Translation         |float[3]|12  |                                            |
|Local Scale               |float[3]|12  |                                            |
|Local Rotation            |float[4]|16  |Quaternion: xyzw                            |
|Inverse global translation|float[3]|12  |                                            |
|Inverse global scale      |float[3]|12  |                                            |
|Inverse global rotation   |float[4]|16  |Quaternion: xyzw                            |
|Name offset               |uint    |4   |Offset is based on this field's position    |

## Index

|Field                     |Type    |Size|Notes                                       |
|--------------------------|--------|----|--------------------------------------------|
|Bone id                   |uint    |4   |                                            |
|Name hash                 |uint    |4   |Hash of the bone's name                     |
