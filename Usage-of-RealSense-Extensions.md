Setup
--------------
Setup the Windows host as https://crosswalk-project.org/documentation/windows/windows_host_setup.html.

Please note that at current stage, you need to install crosswalk-app-tools from git repo:
```
npm install -g https://github.com/crosswalk-project/crosswalk-app-tools.git
```

Please make sure the version of crosswalk-app-tools is above 0.10.0:
```
crosswalk-pkg -v
``` 

Build a Crosswalk app by referring to https://crosswalk-project.org/documentation/windows/build_an_application.html

Use RealSense Extensions
-------------
Get the Crosswalk RealSense extensions. You can either fetch the binary zip from a release or build them by referring to https://github.com/crosswalk-project/realsense-extensions-crosswalk/wiki/Dev-Instructions-for-Windows#building-extensions. 

In either way, you will get a `realsense_extensions` folder containing all extensions. Copy `realsense_extensions` folder to the root directory of your app.

Modify `manifest.json` of your app to include the realsense extensions. And add `--use-rs-video-capture` as Crosswalk command line switch `xwalk_command_line`.

For example, the final `manifest.json` of `myapp` looks like:
```
{
  "name": "My App",
  "start_url": "index.html",
  "xwalk_package_id": "com.example.myapp",
  "xwalk_command_line": "--use-rs-video-capture",
  "xwalk_extensions": [
    "realsense_extensions/enhanced_photography",
    "realsense_extensions/face",
    "realsense_extensions/scene_perception"]
}
```

To learn more about RealSense JavaScript APIs. Please check out the API specifications:
* [Depth Enabled Photography API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/depth-enabled-photography.html)
* [Scene Perception API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/scene-perception.html)
* [Face API](http://crosswalk-project.github.io/realsense-extensions-crosswalk/spec/face.html)

The [source code of Sample App](https://github.com/crosswalk-project/realsense-extensions-crosswalk/tree/v18.6.0/sample) demonstrates how to use them.

Package
----------

Download Crosswalk Windows 18.48.475.0 from https://download.01.org/crosswalk/releases/crosswalk/windows/canary/18.48.475.0/crosswalk-18.48.475.0.zip.

Package app with Crosswalk Runtime and RealSense Extensions to installers.
```
crosswalk-pkg -p windows -c C:\path\to\crosswalk-18.48.475.0.zip myapp
```
There are two outputs:
* `com.example.myapp-0.1.0.0.msi` is the MSI installer without Intel RealSense SDK (RSSDK) runtime installer.
* `com.example.myapp_with_rssdk_runtime_0.1.0.0.exe` is the WiX bootstrapper installer with the RSSDK runtime web installer. It launches the RSSDK runtime web installer to install dependencies during the application installation.