First of all, install the SeeShark [NuGet package](https://www.nuget.org/packages/SeeShark):

On the Visual Studio Package Manager Console:
```
PM> Install-Package SeeShark
```
or on the .NET CLI:
```
dotnet add package SeeShark
```

***

Start by adding a reference to SeeShark at the top of the file, like so:
```cs
using SeeShark;
```

In order to enumerate all the cameras plugged into the PC you use the `CameraManager` class.

```cs
var manager = new CameraManager();
```

The devices will be listed under `manager.Devices`.

After you have chosen your device, you can instantiate it using
```cs
Camera camera = manager.GetCamera(/* int or CameraInfo object */);
```

> **Note:** both `CameraManager` and `Camera` implement [`IDisposable`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), so remember to dispose them after use by calling [`Dispose()`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose), or declare them with the `using var` syntax.

Then, you can listen to the `OnFrame` event that will be called whenever a frame is available, creating the `OnFrameEventHandler()` method.
```cs
camera.OnFrame += OnFrameEventHandler;

void OnFrameEventHandler(object sender, FrameEventArgs e)
{
    // Here you will be using your camera frames.
}
```

You will get access to the frame in `e.Frame`, as well as the status of the frame in `e.Status`. It can either be:
- `NewFrame`: it is a new frame.
- `NoFrameAvailable`: no new frame available, `e.Frame` is the previous frame.
- `EndOfStream`: stream of frames ended. Will probably never happen for a camera.

After you start listening to the event, you can start the capture with
```cs
camera.StartCapture();
```

After you got the frames, you might want to actually use them. For that, you can look into [Saving images](https://github.com/vignetteapp/SeeShark/wiki/Saving-images).