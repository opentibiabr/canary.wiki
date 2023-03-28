# Canary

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

## 3. Install dependencies (vcpkg libraries)
### For x64 processor:
```powershell
.\vcpkg install --triplet x64-windows asio pugixml spdlog curl jsoncpp protobuf parallel-hashmap magic-enum mio luajit libmariadb mpir
```
#### For x86 processor:
```powershell
.\vcpkg install asio pugixml spdlog curl jsoncpp protobuf parallel-hashmap magic-enum mio luajit libmariadb mpir
```

## 4. Download the source code
```powershell
    cd C:\
    git clone --recursive https://github.com/opentibiabr/canary.git
```

## 5. Build

1. Open "**vcxproj/canary.sln**", wait for Visual Studio to open and load.. In "**Build**", select "**Build All**" or "**Build Solution**".

2. Wait for the compilation to finish, the executable and dlls will be generated in the server's main folder.

---
