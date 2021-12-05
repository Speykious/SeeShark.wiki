Alright, so you got your `Camera` device, and you're listening to the `OnFrame` event. 

Now you want to save them to a png or jpg file. How do you do that?

SeeShark is just a camera library and thus does not handle saving images. You can use [`ImageSharp`](https://github.com/SixLabors/ImageSharp) for this.

Ensure that the camera frames are in a pixel format that is readable by ImageSharp, as SeeShark supports a wide variety of pixel formats that ImageSharp does not. This depends from camera to camera, so i'd reccommend [Converting frames between pixel formats](https://github.com/vignetteapp/SeeShark/wiki/Converting-frames-between-pixel-formats) anyway.

Here I'll use the RGBA pixel format, compatible with both SeeShark and ImageSharp.

After installing ImageSharp using [their docs](https://docs.sixlabors.com/articles/imagesharp/), here's a modified version of [their example code](https://docs.sixlabors.com/articles/imagesharp/pixelbuffers.html#loading-raw-pixel-data-into-an-imaget).

```cs
var frame = e.Frame; // Assume this is in RGBA for this example

using (Image<Rgba32> image = Image.LoadPixelData<Rgba32>(frame.RawData, frame.Width, frame.Height))
{
    image.SaveAsJpeg("image.jpg");
}

frame.Dispose(); // Always remember to dispose the frames after use.
```