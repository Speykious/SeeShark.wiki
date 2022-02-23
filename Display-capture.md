Since version 3.0.0, SeeShark now supports display capture!

Using a display with SeeShark is very similiar to [using a camera](Getting-Started).

All you need is a `DisplayManager`.

```cs
var manager = new DisplayManager();
```

Here, exactly as with cameras, you can use `manager.GetDevice()` to get a display device, but instead of returning a `Camera` object, it will return a `Display` object, that behaves in exactly the same way.

> Note: as of right now, you cannot enumerate displays on Windows. The issue is tracked [here](https://github.com/vignetteapp/SeeShark/issues/18).