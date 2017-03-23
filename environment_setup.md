# Required
* Install Git SCM
  * https://git-scm.com/download/win
![git commit options](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/git-install.png)
* Install OpenOCD
  * http://www.freddiechopin.info/en/download/category/4-openocd
  * Project URL: http://openocd.org
* Install Java RE (pick either x86 or x64, you will have to install matching Eclipse CDT)
  * http://www.java.com/en/download/manual.jsp 
* Download and unzip Eclipse (CDT, make sure it matches your Java RE architecture)
  * http://www.eclipse.org/downloads
* Install GNU ARM Eclipse plugin
  * http://gnuarmeclipse.github.io/downloads
  * **[A workaround](http://gnuarmeclipse.github.io/blog/2017/01/29/plugins-install-issue/) may be required to fix SSL issues**
  * Plugin update URL to type into Eclipse is: http://gnuarmeclipse.sourceforge.net/updates
![eclipse gnu arm plugin](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/install-eclipse-openocd.gif)
* Download and install ARM GCC toolset (use installer and default location)
  * https://launchpad.net/gcc-arm-embedded/+download
* Download and install ST-Link USB driver
  * http://www.st.com/web/en/catalog/tools/PF260219
* Download ST-Link firmware update utility (you need to update firmware on your NUCLEO board)
  * http://www.st.com/web/en/catalog/tools/PF260217
![st-link firmware update](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/st-link-firmware-update.png)
* Download and install ST-Link utility (this is used to upload code image to the board)
  * http://www.st.com/web/en/catalog/tools/PF258168
* Install GNU make / gdb (using Cygwin). Make sure to select **make** and **gdb** tools as they aren't installed by default.
  * http://cygwin.com/install.html
![installing make](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/cygwin-make.PNG)
![installing gdb](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/cygwin-install-gdb.PNG)
* Add make and GNU ARM tools to PATH
![add make and GNU ARM tools to path](https://github.com/far-far-away-science/hab-blobs/blob/master/wiki-images/setup-path-environment-variable.PNG)
* Clone Git repository to your local machine
  * git clone https://github.com/far-far-away-science/hab-v2.git

# Optional

* Eagle PCB (required to work with schematic and printed circuit boards layouts)
  * http://www.cadsoftusa.com/download-eagle/
* STM32CubeMX (generates header / source files to initialize the board)
  * http://www.st.com/web/en/catalog/tools/PF259242
* STM32CubeL0 (SDK)
  * http://www.st.com/web/catalog/tools/FM147/CL1794/SC961/SS1743/LN1897/PF260508