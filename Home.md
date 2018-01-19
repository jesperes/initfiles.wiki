# [setup-screens.sh](https://github.com/jesperes/initfiles/blob/master/setup-screens.sh)

This script was written to try to workaround [this bug](https://github.com/linuxmint/Cinnamon/issues/6224) which causes the Linux Mint display applet to freeze the X server when resizing displays.

I work a lot from home, using [NoMachine](https://www.nomachine.com/) to access my Linux machine at work (at the [IAR Systems](https://www.iar.com/) Uppsala office. This means that I often need to switch between screen resolutions. NoMachine can (when connecting) resize the screen to the "local" resolution, but it will not switch off extra screen (leaving windows unaccessible), and it doesn't change it back when disconnecting, causing my screen to have the wrong resolution when I get back to work. Kind of silly that there still is no remote desktop solution on Linux which can handle this case (such as Windows Remote Desktop has been able to do for years).

So, this script uses xrandr to force the screen resolutions to be the right ones, without hitting the bug in the display applet causing a X server freeze.




