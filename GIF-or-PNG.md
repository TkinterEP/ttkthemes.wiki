This library provides a GIF-based and PNG-based copy of some themes. This is the result of the discussion in [#22](https://github.com/RedFantom/ttkthemes/issues/22) and the implementation of [#32](https://github.com/RedFantom/ttkthemes/issues/32). This has some implications for the look of themes.

## PNG and GIF differences
GIF has a smaller colour palette than PNG images, but the difference that is key in the difference in look between the themes is that PNG can support a full alpha channel, while in GIF images this can only be a colour in the palette. In GIF images, pixels can be either fully transparent or fully opaque, while in PNG images pixels can also be partially transparent. This results in a slightly better look of the PNG themes.

## Tkinter PNG support
Tkinter depends on Tk, which in turns relies on Tcl. Tcl is an interpreted language, and when using Tkinter a Tcl interpreter is run alongside the Python interpreter. There are multiple different versions of Tk included with different versions of Python. What version of Tk your Python installation provides, depends on the platform you are running on, Python version and possibly where you got your python installation from. 

The standard Python 2.7 installers for Windows still include `Tk 8.5`, which does not support PNG images by default. Python 3.4+ installers for Windows and the `python-tk` and `python3-tk` packages on Ubuntu do provide `Tk 8.6`, which does support PNG images by default.

## PNG Themes with Tk 8.5
If you would like to still load the PNG-based themes (including dynamic themes), you could install [`python-tkimg`](https://github.com/RedFantom/python-tkimg), to load `TkImg`, a Tk library that brings PNG support (among many other formats) to a Tkinter Tk instance. If Tk 8.5 is detected, `ttkthemes` will automatically attempt to load `tkimg` if it is available.

## PNG Support for ThemedWidget
If you would like to check in your program whether your `ThemedWidget` (`ThemedStyle` or `ThemedTk`) supports PNG-based themes, you can check the `png_support` attribute. If it is set to `True`, PNG-based themes are supported. No action is required to load the PNG-based themes, they are loaded automatically.
