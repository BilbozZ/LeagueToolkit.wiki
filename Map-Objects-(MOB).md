# Map Objects (MOB)
|Field|Type|Size|Notes|
|-----|----|----|-----|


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

|Enum     |Type                      |Size|Notes|
|---------|--------------------------|----|-----|