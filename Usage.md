## Installation
You can install this package by copying the files in this repository to the working directory of your project to use it only within that project, or you can install using `pip` to install globally: `pip install ttk-themes`.

## Usage
Using this project is very simple. You can import the main file with the following import statement:
```python
from ttk-themes import themed_tk as tk   # Also imports the normal tk definitions, such as Button, Label, etc.
import ttk                          # Imports the themed extensions for Tkinter
```
Once you have imported ttk-themes, you can create a `Tk` object from the wrapper named `ThemedTk`:
```python
window = tk.ThemedTk()              # Creates an object for the ThemedTk wrapper for the normal Tk class
window.get_themes()                 # Returns a list of all themes that can be set
window.set_theme("plastik")         # Sets an available theme
```
To add widgets to the window that are also themed, you will have to add them through the ttk module.
```python
button = tk.Button(window, text="Example")     # Not themed
button2 = ttk.Button(window, text="Example2")  # Themed
```

## Example
```python
from ttk-themes import themed_tk as tk
import ttk

window = tk.ThemedTk()
label = ttk.Label(window, text="This is a themed label")
label2 = tk.Label(window, text="This is not a themed label")
button = ttk.Button(window, text="Themed exit button", command=window.destroy)
button2 = ttk.Button(window, text="This is not a themed exit button", command=window.destroy)
label.pack()
label2.pack()
button.pack()
button2.pack()
window.mainloop()
```

