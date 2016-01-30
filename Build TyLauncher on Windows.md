## Notes

- The official TyLauncher is build with Qt 5.5 and Visual Studio C++ 2013
- Compiler toolkit must be same for Qt and TyLauncher

---

## Download and install Qt
### Qt 5.5

- Download and install [Qt libraries 5.5.0 for Windows (VS 2013, 633 M)](http://download.qt.io/archive/qt/5.5/5.5.0/qt-opensource-windows-x86-msvc2013-5.5.0.exe)
- Download and install [Visual Studio C++ 2013 Express](https://www.microsoft.com/en-us/download/details.aspx?id=44914)

---

## Make

1. clone the repository: `git clone https://github.com/luckytianyiyan/TyLauncher.git`
2. use Qt Creator open `TyLauncher/src` folder

### Build Configuration

In Qt Creator `Projects`

![Qt-Creator-Projects](images/Qt-Creator-Projects.png)

#### Step.1 Debug Build Configuration

1. Select `debug` build configuration.

  ![Qt-Creator-Debug-Configuration](images/Qt-Creator-Debug-Configuration.png)

2. Add `after-build` Script

  Add a Build Steps - Custom Process Steps

  ![Qt-Creator-Add-Build-Steps-Debug](images/Qt-Creator-Add-Build-Steps-Debug.png)

  - Commend: `%{sourceDir}\..\scripts\after-build.bat`

  - Arguments: `%{sourceDir} %{buildDir}`

  - Working directory: `%{buildDir}`

#### Step.2 Release Build Configuration( like Step.1 )

1. Select `release` build configuration.

  ![Qt-Creator-Release-Configuration](images/Qt-Creator-Release-Configuration.png)

2. Add `after-build` Script

  The same as the Step.1.2.

#### Step.3 Packaging Build Configuration

> This step is optional

1. Select `release` build configuration.

  ![Qt-Creator-Release-Configuration](images/Qt-Creator-Release-Configuration.png)

2. Add `Packaging` build configuration

  clone `release` build configuration.

  ![Qt-Creator-Release-Packaging](images/Qt-Creator-Release-Packaging.png)

  ![Qt-Creator-New-Packaging](images/Qt-Creator-New-Packaging.png)

3. Add `after-build-packaging` Script

  Add a Build Steps - Custom Process Steps

  ![Qt-Creator-Add-Build-Steps-Packaging](images/Qt-Creator-Add-Build-Steps-Packaging.png)

  - Commend: `%{sourceDir}\..\scripts\packaging.bat`

  - Arguments: `%{sourceDir} %{buildDir} %{CurrentProject:Name} [windows root]`

    > if you packaging x86 application. `[windows root]` is like `C:/Windows/System32`

    `%{sourceDir} %{buildDir} %{CurrentProject:Name} C:/Windows/System32`

    > or x64 application. `[windows root]` is like `C:/Windows/SysWOW64`

    `%{sourceDir} %{buildDir} %{CurrentProject:Name} C:/Windows/SysWOW64`

  - Working directory: `%{buildDir}`
