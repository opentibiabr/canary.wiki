# Microsoft Visual Studio 2022 with Solution

## 1. Download/install the required software

To compile on Windows, you will need to download and install:
* [Git](https://git-scm.com/download/win)
* [Visual Studio 2022 Community](https://visualstudio.microsoft.com/vs/) (compiler and english language pack)
* [vcpkg](https://github.com/Microsoft/vcpkg) (package manager)

## 2. Set up vcpkg

Make sure to follow full installation of `vcpkg`, per [Official Quickstart](https://github.com/Microsoft/vcpkg#quick-start) execute the following in _Powershell_:

To open Powershell navigate to your desired directory e.g. `C:\` and choose `Open PowerShell window here` (shift + right click).

Then you can safely proceed with configuring vcpkg:

```powershell
git clone https://github.com/microsoft/vcpkg
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```

Execute the following command in _Powershell_ with Administrator permission to set vcpkg environment variable:

```powershell
[System.Environment]::SetEnvironmentVariable('VCPKG_ROOT','C:\vcpkg', [System.EnvironmentVariableTarget]::Machine)
```

## 3. Download the source code
```powershell
cd C:\
git clone --recursive https://github.com/opentibiabr/canary.git
```

## 4. Install libraries

Choose one set of libraries, depending on the target platform and execute the following in _Powershell_:

- For 64-bit (x64) build:
```
cd C:\vcpkg
.\vcpkg install --triplet x64-windows asio pugixml spdlog curl jsoncpp protobuf parallel-hashmap magic-enum mio luajit libmariadb mpir abseil argon2 eventpp bext-di
```

- For 32-bit (x86) build:
```
cd C:\vcpkg
.\vcpkg install asio pugixml spdlog curl jsoncpp protobuf parallel-hashmap magic-enum mio luajit libmariadb mpir abseil argon2 eventpp bext-di
```

## 5. Build

1. Open **```vcproj\canary.sln```**. This should launch Visual Studio.

1. Choose build configuration from the drop downs (Release and x64).

1. To start compiling go to the menu Build and choose Build Solution.

---