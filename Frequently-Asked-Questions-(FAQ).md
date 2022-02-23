#### CameraManager throws an exception every time I call its constructor

Ensure that FFmpeg 5 is installed on the system, and call `FFmpegManager.SetupFFmpeg(params string[] paths)` if it isn't installed in the current directory.