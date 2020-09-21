It is possible to use `haskell-gi`, and in particular `gtk+` programs, in MS Windows. (Note that it is possible to run Windows in a VM for development purposes for a 90 day period. Microsoft provides virtual machines [here](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/).)

# Installing the Haskell Platform.

If you are not already using `stack` or `cabal`, you may wish to install the Haskell Platform (which comes with `cabal`). To do so, first install
+ [MSYS2](https://msys2.github.io/), and
+ [The Haskell Platform](https://www.haskell.org/platform/prior.html), any version prior to `8.2.x`. For instance, to install the 64-bit version of `8.0.2-a` [click here](https://www.haskell.org/platform/download/8.0.2/HaskellPlatform-8.0.2-a-minimal-x86_64-setup.exe).

After installing these, open `cmd.exe` with administrator privileges (for instance, in Windows 10 this can be done by searching in the start menu for the command prompt `cmd`, right-clicking on the menu entry, and selecting "Run as administrator"). Then in this command prompt run the following commands to install the necessary libraries
```
SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
SET PKG_CONFIG_PATH=C:\msys64\mingw64\lib\pkgconfig
SET XDG_DATA_DIRS=C:\msys64\mingw64\share

pacman -S -q --noconfirm mingw64/mingw-w64-x86_64-pkg-config mingw64/mingw-w64-x86_64-gobject-introspection mingw64/mingw-w64-x86_64-gtksourceview3
```

After doing this you should have a working development environment, in which `cabal` et al will work normally (a simple example will be described explicitly below). For example, the [Cairo clock](https://github.com/haskell-gi/haskell-gi/blob/master/examples/advanced/Cairo.hs) and [WebKit example](https://github.com/haskell-gi/haskell-gi/blob/master/examples/advanced/SimpleBrowser.hs)s included with `haskell-gi` look like this in Windows 10:

[[images/ExamplesRunningInWindows.png]]

It is also possible to generate Windows installers for `haskell-gi` programs packing the necessary libraries, see [Leksah](https://github.com/leksah/leksah) for a working example.

# Compiling a simple `Hello World` example

Here is a simple example. Save the following code into `Main.hs`:
```haskell
{-# LANGUAGE OverloadedStrings, OverloadedLabels #-}

import qualified GI.Gtk as Gtk
import Data.GI.Base

main :: IO ()
main = do
  Gtk.init Nothing

  win <- new Gtk.Window [ #title := "Hi there" ]

  on win #destroy Gtk.mainQuit

  button <- new Gtk.Button [ #label := "Click me" ]

  on button #clicked (set button [ #sensitive := False,
                                   #label := "Thanks for clicking me" ])

  #add win button

  #showAll win

  Gtk.main
```

## Compiling with `cabal`

To compile with `cabal`, do (in a command prompt without administrator privileges)
```
SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
SET PKG_CONFIG_PATH=C:\msys64\mingw64\lib\pkgconfig
SET XDG_DATA_DIRS=C:\msys64\mingw64\share

cabal update
cabal sandbox init
cabal install gi-gtk
cabal exec -- ghc Main.hs
Main.exe
```

## Compiling with `stack`

Alternatively, if you prefer to use `stack`, you can run the following:
```
SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
SET PKG_CONFIG_PATH=C:\msys64\mingw64\lib\pkgconfig
SET XDG_DATA_DIRS=C:\msys64\mingw64\share

stack update
stack exec --resolver lts-9.21 --package gi-gtk ghc Main.hs
Main.exe
```
(Make sure to pick a resolver that does not use `8.2.x` versions of `ghc`, since these are buggy, and cannot compile `haskell-gi` generated bindings.)

Note that you may need to install the GTK+ libraries first. This may be done by running the following command:

```
stack exec -- pacman -S -q --noconfirm mingw64/mingw-w64-x86_64-pkg-config mingw64/mingw-w64-x86_64-gobject-introspection mingw64/mingw-w64-x86_64-gtksourceview3
```

### Compiling with stack's bundled MSYS2 distribution

Another approach is to use the bundled MSYS2 distribution which comes with `stack` on Windows. If you decide to use this approach, launch the bundled MSYS2 using `stack exec mintty`; then select the appropriate prompt (usually one of the MinGW prompts), and run the following commands:
```
export XDG_DATA_DIRS=/mingw64/share
export PKG_CONFIG_PATH=/lib/pkgconfig

stack exec --resolver lts-9.21 --package gi-gtk ghc Main.hs
```

### A workaround for `stack`

If you are using [`stack`](https://docs.haskellstack.org/en/stable/README/), you might encounter one of the following errors when using the instructions above:

- `inflateValidate` cannot be resolved when loading `libpng16-16.dll`
- ``cairo_gobject_context_get_type cannot be resolved when loading `libcairo-gobject-2.dll` ``
- `Could not resolve symbol "cairo_gobject_context_get_type" in namespace "cairo-1.0"`

To fix these errors, launch the bundled MSYS2 as above using `stack exec mintty`, and then copy `zlib1.dll` from `/mingw64/bin/zlib1.dll` to the directory where stack keeps its copy of GHC. This can be found by running `stack path --programs`. For instance, if one is using `ghc-8.0.2` and has

```
$ stack path --programs
C:\Users\IEUser\AppData\Local\Programs\stack\x86_64-windows
```
then the relevant copy command will be
```
$ cp /mingw64/bin/zlib1.dll /c/Users/IEUser/AppData/Local/Programs/stack/x86_64-windows/ghc-8.0.2/mingw/bin/zlib1.dll
```
(Note that the destination directory will only exist after `stack` has downloaded this version of GHC. Note also that you may have to delete the pre-existing version of `zlib1.dll` first.)

For more details see issue [#3154](https://github.com/commercialhaskell/stack/issues/3154)

## How to contribute to this guide

These instructions are definitely not perfect, so if you are a Windows user and think that any part of this guide can be improved, please go ahead and do so! Thanks to Jacek Podkanski for input on the previous version of this guide.