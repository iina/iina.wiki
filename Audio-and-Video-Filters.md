## Custom Filters

You can add arbitrary video and audio filters in `Video > Video filters` and `Audio > Audio Filters`.

Please refer to mpv's documentation for filter format:

- https://mpv.io/manual/stable/#audio-filters
- https://mpv.io/manual/stable/#video-filters

Most filters in FFmpeg are available directly through mpv.  Run `mpv --af=help` or `mpv --vf=help` to list them.

See mpv documentation for filter parameter syntax.  For example, [here's a screenshot](https://www.dropbox.com/s/f2x4hb3iv9v707a/Screenshot%202019-10-17%2017.36.46.png?raw=1) of using the `acompressor` audio filter to compress the dynamic range.

## Internal Filters

Some features in IINA (crop, flip and audio EQ) are achieved using mpv filters. Those filters should have names begin with `iina`. You are not supposed to change them.

## Hardware Decoding and Video Filters

IINA enables hardware decoding by default. However, most video filter based features **will not work properly** in this situation. 

- Clipping may clip the video from top left corner, instead of center.
- Flip and mirror will not work.

Some of them will be reflected in UI (ticks remain unchecked), but some won't. To use these features properly, disable hardware decoding in `Preference > Codec`.