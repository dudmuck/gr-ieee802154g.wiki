summary of using eclipse for STM32 development
# Cortex-M toolchain install
performed once first time, or when desired to upgrade compiler

obtain from https://launchpad.net/gcc-arm-embedded
# eclipse: installation
performed once first time, or in the rare case of desired eclipse upgrade.

when installing eclipse, also install zylin plugin as described below.

follow instructions at http://gnuarmeclipse.livius.net/blog/install/
generic for all ARM CPU, not just STM32
# eclipse: project creation
performed only when new project is needed.
File -> New -> C project
## eclipse: adding source files to project
## eclipse: include paths
# openocd installation
obtain from https://sourceforge.net/projects/openocd/files/openocd/
## eclipse: zylin plugin installation
only performed once during eclipse installation

use eclipse update sitehttp://opensource.zylin.com/zylincdt as described at http://opensource.zylin.com/embeddedcdt.html
## openocd use
### running openocd (acts as GDB-server)
openocd must be ran from the eclipse project directory (current working directory) in order to load the correct .elf file into target flash

run from eclipse project directory: <code>openocd -f openocd/interface/stlink-v2.cfg -f openocd/target/stm32lx_stlink.cfg</code>
## eclipse: debugging using openocd
# using printf
# USB projects, from STM32_USB-FS-Device_Lib_V4.0.0