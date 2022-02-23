First of all, install the SeeShark [NuGet package](https://www.nuget.org/packages/SeeShark):

On the Visual Studio Package Manager Console:
```
PM> Install-Package SeeShark
```
or on the .NET CLI:
```
dotnet add package SeeShark
```

You'll also need the [ffmpeg 5](https://github.com/BtbN/FFmpeg-Builds/releases) native shared libraries on your system.

If you are having trouble loading FFmpeg libraries, [see how you can debug it](https://github.com/vignetteapp/SeeShark/wiki/Debug-FFmpeg-Loading).

***

Start by adding a reference to SeeShark at the top of the file, like so:
```cs
using SeeShark.Device;
```

In order to enumerate all the cameras plugged into the PC you use the `CameraManager` class.

```cs
var manager = new CameraManager();
```

The devices will be listed under `manager.Devices`.

After you have chosen your device, you can instantiate it using
```cs
Camera camera = manager.GetDevice(/* int or CameraInfo object */);
```

> **Note:** both `CameraManager` and `Camera` implement [`IDisposable`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), so remember to dispose them after use by calling [`Dispose()`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable.dispose), or declare them with the `using var` syntax.

Since SeeShark 3.0.0, there are now two ways of getting image frames: a [synchronous](#getting-frames-synchronously) way and an [asynchronous](#getting-frames-asynchronously) one. (you can not use both at the same time)

***

### Getting frames synchronously
All you need to do, is call either `camera.GetFrame()` or `camera.TryGetFrame(out Frame frame)`

The difference between the two methods is that the first will throw when there are no more frames, while the latter one will not, as it reports a status.

Additionally, the latter one can also report when a frame gets duplicated, by returning `DecodeStatus.NoFrameAvailable`.

***
### Getting frames asynchronously
You can listen to the `OnFrame` event, that will be called whenever a frame is available, creating the `OnFrameEventHandler()` method.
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
***

After you got the frames, you might want to actually use them. For that, you can look into [Saving images](https://github.com/vignetteapp/SeeShark/wiki/Saving-images).