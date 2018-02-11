# Binary INI (INIBIN)
|Field|Type|Size|Notes|
|-----|----|----|-----|

## Header
|Field             |Type                  |Size  |Notes                      |
|------------------|----------------------|------|---------------------------|
|Version           |byte                  |1     |Version of this INIBIN file|
|Version Padding   |byte[3]               |3     ||
|Value Count       |uint                  |4     |String Count in the string set of a V1 INIBIN file (V1 only)|
|String Data Length|ushort or uint        |2 or 4|Size of the string set of a V1 INIBIN file (If Version == 1 then ushort, If Version == 2 then uint)|
|Flags             |[SetFlags](#set-flags)|2     |Specifies which set types are present in a V2 INIBIN file (V2 only)|

## Set
|Field|Type|Size|Notes|
|-----|----|----|-----|

## Set Flags
|Flags : ushort         |Notes|
|-----------------------|-----|
|Int32List              ||
|Float32List            ||
|FixedPointFloatList    ||
|Int16List              ||
|Int8List               ||
|BitList                ||
|FixedPointFloatListVec3||
|Float32ListVec3        ||
|FixedPointFloatListVec2||
|Float32ListVec2        ||
|FixedPointFloatListVec4||
|Float32ListVec4        ||
|StringList             ||
