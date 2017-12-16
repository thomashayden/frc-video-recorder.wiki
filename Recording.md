# Preparation
Before you record you will want to make sure that everything is configured correctly and that you know how to operate it.

## Setting the directory to record:
In VLC: Tools -> Preferences: Input/Codecs -> Record directory or filename -> Browse

Browse to the `raw_recordings` folder inside the splitting folder, or you can record elsewhere and copy the file there afterwards.

Next in VLC: View -> Advanced controls

This enables a record button on the controls at the bottom of the window.

# Recording
When the livestream starts, run `livestreamer --twitch-oauth-token xxxxxxxxxxxxxxxxxxxx twitch.tv/channel best` and press the record button to start recording. It is okay if there is nothing happening, it's better to get extra video than not enough video. At this point, you can do whatever you want until the stream ends. It is recommended to check in on the stream every so often to make sure nothing has gone wrong.

If you want, you can stop and start the stream occasionally when there is a break in the action to make the splitting job easier.