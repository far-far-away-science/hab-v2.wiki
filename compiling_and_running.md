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

# Debug

1. Go to the folder where you unzipped OpenOCD
1. Go to **scripts** folder and create file **openocd.cfg** which contains one line:

```
gdb_memory_map disable
```

1. Go to **scripts\board** folder and copy file **st_nucleo_l1.cfg** to **st_nucleo_l0.cfg**
1. Open new st_nucleo_l0.cfg file and make sure it looks like this (make sure you use **stm32l0.cfg** and not **stm32l1.cfg**):

```
source [find interface/stlink-v2-1.cfg]
transport select hla_swd
source [find target/stm32l0.cfg]
reset_config srst_only
```