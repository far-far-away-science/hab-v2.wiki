# Opening project in Eclipse

1. Start eclipse
1. When you see "Select a workspace" window either use default location or enter the one you want to use
1. Close welcome screen
1. Right click in "Project Explorer" and select "Import...", then open "General" select "Existing Projects into Workspace" and click "Next" button
1. Browse for the project location (should be in: {gitroot}\hab-v2\software\com-telemetry). Press "OK".
1. Press "Finish"
![eclipse setup](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-setup-workspace.gif)

# Compile and Run

1. Compile project (CTRL+B)
1. Plug your NUCLEO board to your PC's USB port
1. Then start ST-Link utility
1. Connect to device
1. Select binary image to flash
1. Program it!!!
![ST-Link flashing program](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/st-link-program.gif)

# Calling ST-Link from Eclipse

* To save work opening and closing ST-Link (you cannot debug while it's opened and vice versa) you can configure ST-Link as an external tool in Eclipse.
* Open external tools configuration
![externhal tools config](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/st-link-in-eclipse-run-config.png)
* Add new program and configure it thusly:
* Location is a path to **ST-LINK_CLI.exe** file
* Working directory should be set to:
```
${workspace_loc:/com-telemetry/${config_name:com-telemetry}}
```
![configure st-link](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/st-link-in-eclipse.PNG)

# Debug

* Go to the folder where you unzipped OpenOCD
* Copy **\hab-v2\tools\openocd\scripts\openocd.cfg** file to OpenOCD **scripts** folder.
* Copy **\hab-v2\tools\openocd\scripts\board\st_nucleo_l073.cfg** file to OpenOCD **scripts\board** folder.
* Now go to Eclipse. Go to "Window\Preferences" menu. Select "Run\Debug\OpenOCD"
* In a "Folder" specify bin-x64 folder (in a directory where you installed your OpenOCD)
![openocd path](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-openocd-1.PNG)
* Go to menu "Run\Debug Configurations" and select "GDB OpenOCD Debugging"
* Add new launch configuration using (+) icon above the list
* Select project you want to debug by pressing "Browse" button
* Add the following to the **C/C++ Application**
```
${config_name:com-telemetry}/com-telemetry.elf
```
* Select **Use Active** in **Build configuration**
![main config](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-openocd-2.PNG)
* Go to "Debugger" tab and enter the following text into "Config options:"
```
-f openocd.cfg -f interface/stlink-v2-1.cfg -f board/st_nucleo_l073.cfg
```
* In "GDB Client Setup/Executable" enter full path to "arm-none-eabi-gdb.exe" file.
![debug config](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-openocd-3.PNG)
* Go to "Common" tab and select project you want to debug in "Shared file".
![common config](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-openocd-4.PNG)
* Now you can start debugger by selecting Bug icon in toolbar and picking configuration you just created.
![start debugger](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/eclipse-debug.png)