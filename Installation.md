This project can be installed by using the PyPI package, by typing the following in either `cmd` or your preferred terminal emulator:

```bash
sudo -H python -m pip install -U pip setuptools  # Update pip and setuptools
python -m pip install ttkthemes
```
Use `python3` if you would like to install it for Python 3. After executing this command, the package is ready to be used in your projects.

## Wheels vs. Sdist
A wheel package includes only the compiled library files for the operating system the wheel was built for. The source distributions include the compiled library files for all platforms.

The reason the source distributions also include compiled files is simply because compiling the `TkImg` library on a Windows-system would be extremely complicated to set-up. On Linux it is certainly doable, though still not quite easy. So, in order to support *all* operating systems `TkImg` provides support for with a source distribution, compiled files for all platforms are included.