Prerequisites
------------
1. A PC with Windows 8.1 or later OS and Haswell or later CPU as host machine.
1. Setup the build environment on Windows as https://crosswalk-project.org/contribute/building_crosswalk.html.
1. Install Visual Studio 2013 Update 5.

Fetching Code
-----
Generate the `.gclient` file by executing following command:
```
gclient config --spec=solutions=[{'name':'src','url':'https://github.com/crosswalk-project/crosswalk-extensions-sdk.git','deps_file':'DEPS','managed':True,'custom_deps':{'extensions':'https://github.com/crosswalk-project/realsense-extensions-crosswalk.git'}}]
```

Or you can create the `.gclient` file by copying/pasting the following text into it:
```
solutions = [
  { 'name' : 'src',
     'url' : 'https://github.com/crosswalk-project/crosswalk-extensions-sdk.git',
     'deps_file' : 'DEPS',
     'managed' : True,
     'custom_deps' : {
       'extensions' : 'https://github.com/crosswalk-project/realsense-extensions-crosswalk.git'
     }
  }
]
```

Then sync the solution:

```
gclient sync
```

Generating Project
---------
After code fetched, enter `src` directory:
```
cd src
```

Generate project by `gn`:
```
gn gen out\Release_x64 --args="is_debug=false"
```

* Remove `is_debug=false` from `--args` if you want a Debug build.
* The CPU arch will be detected automatically, if you need build 32-bit binary on 64-bit system, append `target_cpu=x86` to `--args`.

Building Extensions
---------
In `src` directory, execute:
```
ninja -C out\Release_x64 dist
```

After build succeeds, the extension DLLs are generated in `out\Release_x64` directory. Currently they include `enhanced_photography.dll`, `face.dll` and `scene_perception.dll`.

It also generates the extensions with crosswalk-app-tools hooks for package. The output is `realsense_extensions` directory which looks like:
```
realsense_extensions/
├── enhanced_photography
│   ├── enhanced_photography.dll
│   └── XWalkExtensionHooks.js
├── face
│   ├── face.dll
│   └── XWalkExtensionHooks.js
└── scene_perception
    ├── scene_perception.dll
    └── XWalkExtensionHooks.js
```

Testing Extensions
--------
You need a Windows device with RealSense R200 camera (system-integrated or peripheral). Please install the RealSense camera driver (DCM), RealSense SDK (RSSDK) runtime and fetch a copy of Crosswalk for Windows on that device.

Install R200 DCM 2.1 HF1 2.1.24.6664 from https://downloadmirror.intel.com/25044/eng/intel_rs_dcm_r200_2.1.24.6664.exe

Install RSSDK runtime 8.0.24.6528 from http://registrationcenter-download.intel.com/akdlm/irc_nas/8516/intel_rs_sdk_runtime_8.0.24.6528.exe

Download Crosswalk for Windows from https://download.01.org/crosswalk/releases/crosswalk/windows/canary/18.48.475.0/crosswalk-18.48.475.0.zip. Please note this is a x64 build. So you need to use x64 build of extensions with it.

Enter directory of sample 
```
cd C:\path\to\src\extensions\sample
```

Start local HTTP server
```
python -m SimpleHTTPServer
```

Launch sample
```
C:\path\to\crosswalk\xwalk.exe --use-rs-video-capture --allow-external-extensions-for-remote-sources --external-extensions-path=C:\path\to\src\out\Release_x64 http://localhost:8000/index.html
```

Please refer to https://crosswalk-project.org/documentation/windows/run_on_windows.html for more information.

Debugging
--------
1. Debugging C++: use Visual Studio to attach to xwalk extension process
2. Debugging JavaScript: launch 1xwalk.exe` with `--remote-debugging-port=9222` and navigate Chrome to `localhost:9222`
3. Alternatively, you can launch `xwalk.exe` with `--enable-inspector` and right-click to inspect an element.

Please refer to https://crosswalk-project.org/documentation/windows/web_inspector_debugging.html for more information.

Linting
--------
1. Please refer to https://developers.google.com/closure/utilities/docs/linter_howto to install `gjslint`
2. Please make sure `gjslint` (Google Closure Lint) is in your PATH.
3. Please change directory to `extensions` and execute `..\tools\lint.py` to lint current change. Use `--base=hash` to lint the change comparing to previous git commit.

Building Sample App Installer
---------
Install crosswalk-app-tools from git repo: 
```
npm install -g https://github.com/crosswalk-project/crosswalk-app-tools.git
```
You may need to install [WiX Toolset](http://wixtoolset.org/). Please refer to https://github.com/crosswalk-project/crosswalk-app-tools for details.

Make sure you have `crosswalk-pkg` installed correctly by checking the version:
```
crosswalk-pkg -v
```

It should be `0.10.0` or later.

Download Crosswalk Windows build from https://download.01.org/crosswalk/releases/crosswalk/windows/canary/18.48.475.0/crosswalk-18.48.475.0.zip and set the `XWALK_HOME` environment variable pointing to crosswalk zip. e.g:
```
set XWALK_HOME=C:\path\to\crosswalk-18.48.475.0.zip
```

In `src` directory, please make sure the project is already generated, then build sample app by executing:
```
ninja -C out\Release_x64 sample_app
```

After build succeeds, the sample app installer is generated under `out\Release_x64` directory. There are `org.crosswalk_project.rs_sample-<version>.msi` and `org.crosswalk_project.rs_sample_with_rssdk_runtime_<version>.exe`.