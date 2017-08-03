## Current status in SVP support

SVP needs mpv with VapourSynth support, which in turn requires python3. However we haven't come up with a way to include a complete python runtime into IINA, so in order to use SVP you would need to build mpv and use it instead of the one provided in application bundle.

## Short Instructions (for people who are familiar with those operations)

1. Install CLT.
2. Install Homebrew.
3. Install mpv via homebrew with options `--with-uchardet --with-libbluray --with-vapoursynth`.
4. Remove `libmpv*.dylib` in `IINA.app/Frameworks`.
5. (Recommendation from SVP dev) In SVP settings, change `main`-`setup`-`mpv` to `/tmp/mpvsocket;/tmp/iinasocket`.
6. Add MPV option `input-ipc-server=/tmp/iinasocket` to IINA.
7. ???
8. Profit!

## Long Instructions (detailed)
Install command line developer tools by : 

`xcode-select --install`

install brew

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

pwd

`brew install mpv --with-youtube-dl --with-uchardet --with-libbluray --with-vapoursynth`

delete libmpv* in Framework/
