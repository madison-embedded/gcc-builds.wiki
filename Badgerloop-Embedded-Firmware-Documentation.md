# Design Paradigms

### _Single Microcontroller_

* [STM32F767ZI](http://www.st.com/en/microcontrollers/stm32f767zi.html), [STM32 Nucleo 144](http://www.st.com/en/evaluation-tools/nucleo-f767zi.html) Development Platform

### _From-scratch Firmware_ 

Toolchain:

* [arm-none-eabi-gcc](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
* [make](https://www.gnu.org/software/make/)
* [Ubuntu Gnome 16.04 LTS](https://ubuntugnome.org/)

Makefile flexibility allows for `make install` re-flashing. All compiler arguments and linker script entries are intentional, no aspect of the build process is abstracted away.

### _Non-blocking I/O_

* Ethernet
* I2C
* UART
* Rising-Edge Detection

### Single Thread Super-loop

Avoids overhead of context switches and kernel-level time slice management. This requires manual time slice analysis for blocking calls but in the end allows for the greatest amount of control. Timing events with a 1ms global SysTick-interrupt based timer variable allows the system architect to parameterize event intervals and tune the system from slow to fast

* 1ms SysTick timer interrupt
* Clock-cycle performance tested DAQ and communication
  TODO: screenshot

### _Runtime Debugging_

* Command-line Interface
  TODO: screenshot

### _Custom State Machine Architecture_

Emphasis on code readability by setting up state entrance, exit and 