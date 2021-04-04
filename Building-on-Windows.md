To build on windows follow these steps *exactly*.

__Instructions here are subject to change!__

1. Make sure you have visual studio 2019 community or professional. **NOT** Visual Studio Code.
2. Download and install cmake from [here](https://cmake.org/download/) and install it to the system path.
3. Download windows version of git [here](https://git-scm.com/download/win) install it to your path.
3. Download the latest windows build of OpenSSL (64-Bit) [from here](https://slproweb.com/products/Win32OpenSSL.html). Be sure to install the **full** (not light) version from an MSI file [(direct link)](https://slproweb.com/download/Win64OpenSSL-1_1_1k.msi).
4. Open a command prompt window.
5. Change to the directory where you want to clone the sources.
6. Issue the command: `git clone https://github.com/brainboxdotcc/DPP.git`
7. Issue the command: `cd DPP`
8. Issue the command: `mkdir build` followed by `cd build`
9. Issue the command: `cmake -DCMAKE_WINDOWS_EXPORT_ALL_SYMBOLS=TRUE -DBUILD_SHARED_LIBS=TRUE ..`:
10. `cmake` will output information, if this succeeds this data will end with `--- Build files have been written to ...`
[[images/cmake.png]]
11. Open your build folder (where you just ran `cmake`) in windows explorer, double click `test.sln` to open the project in Visual Studio 2019
12. In the solution explorer, right click on the `dpp` project in the solution, choose `properties` (the bottom-most option), and go to `VC++ Directories`.
13. Under `Library Directories` add `;C:\Program Files\OpenSSL-Win64\lib\VC` to the end of the value so it should read `$(VC_LibraryPath_x64);$(WindowsSDK_LibraryPath_x64);C:\Program Files\OpenSSL-Win64\lib\VC`.
[[images/libdirs.png]]
14. Build the entire solution
15. The project should build, but cannot run yet. Search for the file `spdlogd.dll` within the build directory, and copy or move it to the same directory as `test.exe` and `dpp.dll`
16. Build a `config.json` file in the directory above the `test.exe` containing a valid bot token and shard count.
17. Start the test bot!
[[images/runbot.png]]
