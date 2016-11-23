**Basic Idea:** Bundle our own, platform-specific [cate-conda](https://github.com/CCI-Tools/cate-conda) installer with electron. Execute cate-conda installer in [slient mode](http://conda.pydata.org/docs/help/silent.html) when cate-desktop app is started for the very first time.

Note, we have to *install* Python + cate-core into our electron application directory, because currently [Anaconda/MiniConda environments are not relocatable](https://docs.continuum.io/anaconda/faq#how-do-i-move-anaconda-from-one-directory-to-another). See also Anaconda [issue #270](https://github.com/ContinuumIO/anaconda-issues/issues/270).

## Installing Electron and cate-desktop app

We currently use [electron-builder](https://github.com/electron-userland/electron-builder) to build the cate-desktop installers. The built installers are one-click installers, and Cate will be installed into typical, platform-spacific location. The user has no choice where Cate will finally be installed. 

We should [configure electron-builder](https://github.com/electron-userland/electron-builder/wiki/Options) to also include a platform-specific cate-core installer.

## Installing Python and cate-core

### Windows

If cate-desktop is installed into `%CATE_HOME%`, then the following command must be executed in order to install a MiniConda Python environment plus cate-core and its dependencies:

    start /wait "" %CATE_HOME%\cate-core-0.6.0-Windows-x86_64.exe /AddToPath=0 /RegisterPython=0 /S /D=%CATE_HOME%\python

### Linux and Darwin

TODO