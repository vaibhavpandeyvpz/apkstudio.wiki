This page will provide general instructions to help you build **APK Studio** from source code on a [Qt](http://doc.qt.io/qt-5/supported-platforms.html) supported platform.

## Preparation
You will need to install [Qt](https://www.qt.io/) first on your system. This method can vary depending on your distribution. This can be achieved either by using official [Qt](https://www.qt.io/) releases available on [this page](https://www.qt.io/offline-installers) or following below steps.

### Linux (Ubuntu)
On [Ubuntu](https://ubuntu.com/)/[Debian](https://debian.org/) systems, you may install [Qt](https://www.qt.io/) via [Stephen Binner](https://launchpad.net/~beineri/+ppa-packages)'s PPA as shown below:
```bash
sudo add-apt-repository ppa:beineri/opt-qt-5.12.3-xenial
sudo apt update
sudo apt install libgl1-mesa-dev qt512base
```

### Mac OS X
On [Mac OS X](https://www.apple.com/in/macos/) systems, [Qt](https://www.qt.io/) can be installed via [Homebrew](https://brew.sh/) as follows:
```bash
brew update
brew install qt
brew link --force qt
```

### Windows
On [Windows](https://www.microsoft.com/en-in/windows), official [Qt](https://www.qt.io/) releases are recommended.

## Build
Once [Qt](https://www.qt.io/) is installed, you can now build it from source. Just open a **Command Prompt** (on Window) or **Terminal** (on Linux and Mac OS X) and follow given instructions:

### Linux
```bash
source /opt/qt512/bin/qt512-env.sh
git clone https://github.com/vaibhavpandeyvpz/apkstudio.git
mkdir build && cd build
qmake apkstudio.pro CONFIG+=release ../apkstudio
make
```

### Mac OS X
```bash
git clone https://github.com/vaibhavpandeyvpz/apkstudio.git
mkdir build && cd build
qmake apkstudio.pro CONFIG+=release ../apkstudio
make
macdeployqt ApkStudio.app
```

### Windows
```bash
set QTDIR=C:\Qt\Qt5.12.3\msvc2015
set PATH="%QTDIR%\bin";%PATH%
call "C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat" x86
git clone https://github.com/vaibhavpandeyvpz/apkstudio.git
mkdir build && cd build
qmake apkstudio.pro CONFIG+=release ../apkstudio
nmake
windeployqt release\ApkStudio.exe
```