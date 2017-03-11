## Custom Filters

You can add arbitrary video and audio filters in `Video > Video filters` and `Audio > Audio Filters`.

Please refer to mpv's documentation for filter format:

- https://mpv.io/manual/stable/#audio-filters
- https://mpv.io/manual/stable/#video-filters

## Internal Filters

Some features in IINA (crop, flip and audio EQ) are achieved using mpv filters. Those filters should have names begin with `iina`. You are not supposed to change them.

## Hardware Decoding and Video Filters

IINA enables hardware decoding by default. However, most video filter based features **will not work properly** in this situation. 

- Clipping may clip the video from top left corner, instead of center.
- Flip and mirror will not work.

Some of them will be reflected in UI (ticks remain unchecked), but some won't. To use these features properly, disable hardware decoding in `Preference > Codec`.