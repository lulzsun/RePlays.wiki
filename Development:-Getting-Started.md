Want to help contribute to RePlays? Great! This page will help you get started on how to setup your dev environment and debug the RePlays app.

Prerequisites:
* Visual Studio 17 2022
* Node (14.15.4)
* Knowledge in C# and Typescript (React.js)

Optional:
* Visual Studio Code
* OBS Studio 27.2.4
* Cmake (if you are planning to build libobs yourself)

Visual Studio will be the main IDE for this guide.

# 1. Clone the repository
Using git or using your preferred method of cloning.
 * `git clone https://github.com/lulzsun/RePlays.git`
# 2. Open the Visual Studio project
 * Open `RePlays.sln` from the root folder
# 3. Run npm install
 * In the project's ClientApp folder, run `npm install` (from cmd/powershell)
    * This will download the necessary node modules for the React.js portion of the app
    * Optionally, this step can be skipped
# 4. Copy libobs to Debug folder
libobs is necessary for debugging and is not included with the project, the required files must be placed here:

`~bin\Debug\net5.0-windows`

At the time of writing this guide, you have a few options for where to get libobs:
   1. Copy libobs from the official RePlays release
   2. Copy libobs from the official OBS Studio 27.2.4 release
   3. Copy libobs from the Streamlabs\obs-studio-node 27.5.32 hosted release
   3. Build it yourself
### 1. Copy libobs from RePlays/OBS Studio/Streamlabs
This step will be using Streamlabs as an example, you can download their libobs release [here](https://obsstudios3.streamlabs.com/libobs-windows64-release-27.5.32.7z).

NOTE: Copying other versions of libobs that do not match the current release may cause different debugging results. It is recommended that you build libobs yourself or at the very least copy from RePlays production release.

The required files and folders are as follows:
```
- packed_build
    - bin
        - 64bit
            - obs.dll & ~dependencies/.dlls, etc. files~
    - cmake
    - data
    - include
    - obs-plugins
```

and must be copied to the debug folder like so:

```
- bin\Debug\net5.0-windows
    - data
    - obs-plugins
    - obs.dll & ~dependencies/.dlls, etc. files~
    - obs_net.example.exe
```

### 2. Build libobs yourself
This is the best way if you want to match similar results to production.

There is an included build script in the root folder to make life a lot easier. This requires you to have Cmake and Visual Studio 17 2022 installed on your system.

1. Run `build-libobs.cmd` in cmd/powershell from root 

