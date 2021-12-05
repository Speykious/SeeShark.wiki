If you want to get notified whenever a new camera is connected or disconnected, you can use the `CameraManager` class.

From your instance of `CameraManager` that you created to instantiate cameras, you'll find two events: `OnNewDevice` and `OnLostDevice`.

In order to properly get notified though, you'll need to perform a sync operation.

There are two ways to perform sync operations:

- The automatic way, updating every second, only requires you to call `manager.StartWatching()` (and `manager.StopWatching()` to stop updating).

- The manual way, requires you to call the blocking method `manager.SyncCameraDevices()` every time.