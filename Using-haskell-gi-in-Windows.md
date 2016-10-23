It is possible to use `haskell-gi` (and in particular, `gtk+` programs) in MS Windows. The most convenient way is via [MSYS2](https://msys2.github.io/) and [Chocolatey](https://chocolatey.org/). After installing these, run in a command prompt
```
SET PATH=%APPDATA%\cabal\bin;C:\msys64\mingw64\bin;C:\msys64\usr\bin;C:\ProgramData\chocolatey\lib\ghc\tools\ghc-8.0.1\bin;C:\ProgramData\chocolatey\lib\cabal\tools;%PATH%
SET PKG_CONFIG_PATH=C:\msys64\mingw64\lib\pkgconfig
SET XDG_DATA_DIRS=C:\msys64\mingw64\share
choco install ghc --version 8.0.1
pacman -S -q --noconfirm mingw64/mingw-w64-x86_64-pkg-config mingw64/mingw-w64-x86_64-gobject-introspection mingw64/mingw-w64-x86_64-gtksourceview3 mingw64/mingw-w64-x86_64-webkitgtk3
```
(Note that it is possible to run Windows in a VM for development purposes for a 90 day period. Microsoft provides virtual machines [here](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/).)

After doing this you should have a working development environment, in which `cabal` et al will work normally. For example, the [Cairo clock](https://github.com/haskell-gi/haskell-gi/blob/master/examples/Cairo.hs) and [WebKit example](https://github.com/haskell-gi/haskell-gi/blob/master/examples/SimpleBrowser.hs)s included with `haskell-gi` look like this in Windows 10:

[[images/ExamplesRunningInWindows.png]]

It is also possible to generate Windows installers for `haskell-gi` programs packing the necessary libraries, see [Leksah](https://github.com/leksah/leksah) for a working example.