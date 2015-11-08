## Update
MITIE now has [pre-compiled Python 2.7 binaries](https://github.com/mit-nlp/MITIE#precompiled-python-27-binaries) which will make the installation process easier for Python users on Windows.  The instructions below are for building a shared library from source

=====
The best way to install [MITIE](https://github.com/mit-nlp/MITIE) is with [CMake](https://cmake.org/), and I've found that the easiest way to get CMake on Windows is by installing it with [Cygwin](https://www.cygwin.com/) by selecting "cmake" under "Devel" during setup.

While you are doing this, also make sure that PyQt4 is being included by checkin under "Python" during setup.

This should make building MITIE super easy, but then you are left with two problems:
* You still don't have nltk
* PyQ44 will not work correctly because you still don't have enough tools installed.

### NLTK
To get nltk, first install `pip` if you do not have it already.  Do this in cygwin with: `easy_install-2.7 pip`

Then you can use `pip install nltk` to install nltk.  If the app complains about missing files, you probably need to download nltk's 'punkt' tokenizing package.  Do this with

```python
import nltk
nltk.download()
```

Then use the interactive GUI to navigate to 'punkt' and download it.

### PyQt4

When PyQt4 is installed with Cygwin, it expects to behave like a Unix package.  Specfically, it expects you to run an X server.  So when you are setting up Cygwin, make sure you also include the X11 tools (particularly the xorg-server package, and xterm).  To run an X server:

* Run `startx` OR `xwin -multiwindow`
* Right click on the X icon in your taskbar
* Hover to "Applications"
* Select "xterm"
