# Introduction #

COZER is a Python program that requires in addition to Python itself the following programs: MikTeX for generating reports and wxPython for graphical user interface.
Adobe Reader is optional but highly recommended for printing reports in PDF format (by default, MikTeX provides Yap that can be used for printing reports in DVI format). Get [Adobe Reader](https://get.adobe.com/reader/otherversions/) and after installing it, add the directory containing AcroRd32.exe to environment variable PATH.
Finally, to grap/update COZER program from its GitHub repository, see below.

# Installation #

Below follows detailed instructions on how I recently (July 2020) set up COZER under Windows 10:

  * Download [Python 2.7](http://python.org/ftp/python/2.7.3/python-2.7.3.msi), run to install.
  * Download [wxPython](http://downloads.sourceforge.net/wxpython/wxPython2.8-win32-unicode-2.8.12.1-py27.exe), run to install.
  * Download MikTeX: go to http://miktex.org/2.9/setup and download  "Basic MiKTeX 2.9" Installer; run to install.
  * Download [GitHub Desktop](https://central.github.com/deployments/desktop/desktop/latest/win32?format=msi), run to install. When asking for GitHub username, just ignore it: cloning COZER does not require GitHub account.
  * Run GitHub Desktop and clone the latest COZER from GitHub repository: https://github.com/pearu/cozer
  * To update COZER, run GitHub Desktop and do pull.

# Usage #

Assuming that installation went smoothly and the COZER source code path https://github.com/pearu/cozer is cloned to a directory `cozer`, go to this directory and double-click on the `cozer.py` script.
That should open COZER graphical user interface.