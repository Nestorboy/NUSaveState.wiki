## Callbacks

The 'Callback Reciever' recieves custom events from the NUSaveState behaviour in order for you to use the events to initialize and update your scripts accordingly.

| Name | Description |
| --- | --- |
| _SSSaved | Called as soon as all the data has been saved. |
| _SSLoaded | Called as soon as all the data has been loaded. |
| _SSSaveFailed | Called when saving data failed. |
| _SSLoadFailed | Called when loading data failed. |
| _SSPostSave | Called after saving the data and the user has switched out of the last data avatar. |
| _SSPostLoad | Called after loading the data and the user has switched out of the last data avatar. |
| _SSProgress | Called continuously whilst saving or loading data in order to be used for a progress indicator. |

When using the `_SSProgress` callback, you can retrieve the value of the property `Progress` or variable called `progress`. The value range of Progress is between 0 to 1, and it indicates how much data has been processed so far.
During the `_SSProgress` callback, it's also possible to determine the state of the NUSaveState by accessing the `ProgressStatus` property in U#, or by getting the `progressStatus` variable if you're using regular Udon Graph.

## Data Instructions

| Type | Bits |
| --- | --- |
| int | 32 |
| uint | 32 |
| long | 64 |
| ulong | 64 |
| short | 16 |
| ushort | 16 |
| byte | 8 |
| sbyte | 8 |
| char | 16 |
| float | 32 |
| double | 64 |
| decimal | 128 |
| bool | 1 |
| Vector2 | 64 |
| Vector3 | 96 |
| Vector4 | 128 |
| Vector2Int | 64 |
| Vector3Int | 96 |
| Quaternion | 128 |
| Color | 128 |
| Color32 | 32 |

## Extra Notes
* When initially importing the prefab, it's important to get the `VRCSDK3A.dll` and `VRCSDK3A.dll.meta` in order for the VRC Animator State Behaviours to work as intended.
* Each data avatar is used to store up to 32 bytes or 256 bits in their parameters.
* It takes roughly 22 frames to write to all of the parameters, but reading is pretty much instant.
* Since the velocity parameters are used to write data, it is incredibly important that the player is not able to move whilst saving.
* Booleans were a special case as they were all appended at the end of all the data so that multiple could be packed into the same byte(s) without having to shift every other byte by individual bits. As of v1.3.0 this has been changed and bits are now stored in the data stream, and they shift the remaining bytes by individual bits.
* Mods which prevent or change the behaviour of stations will most likely prevent the user from saving.