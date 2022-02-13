## NUSaveState Callbacks

The 'Callback Reciever' recieves custom events from the NUSaveState behaviour in order for you to use the events to initialize and update your scripts accordingly.

| Name | Description |
| --- | --- |
| _SSSaved | Called as soon as all the data has been saved. |
| _SSLoaded | Called as soon as all the data has been loaded. |
| _SSSaveFailed | Called when saving data failed. |
| _SSLoadFailed | Called when loading data failed. |
| _SSPostSave | Called after saving the data and the user has switched out of the last data avatar. |
| _SSPostLoad | Called after loading the data and the user has switched out of the last data avatar. |
| _SSProgress | Called every frame when the variable called "Progress" has been update. |