One of the methods to use the `ttkthemes` package is by importing the `ThemedStyle` class. This class allows you to add themeing to an existing `Tk`-instance (or even a child-class instance, as long as it inherits from `Tk` and calls its `__init__`). For example:

```python
import tkinter as tk
from ttkthemes import ThemedStyle

root = tk.Tk() # Or your own custom class for that matter, or whatever 
               # way you want to get your Tk instance
style = ThemedStyle(root)
style.set_theme("plastik")
```

It is also possible to use a `ThemedStyle` in your custom class' `__init__`:

```python
import tkinter as tk
from ttkthemes import ThemedStyle

class CustomTk(tk.Tk):
    def __init__(self, *args, **kwargs):
        tk.Tk.__init__(self, *args, **kwargs)
        self.style = ThemedStyle(self)  # Like other Tkinter classes, a Style can take a master argument
        self.style.set_theme("plastik")
        # Do some cool stuff here
    
    def do_something_cool(self, *args):
        print("Something cool!")
