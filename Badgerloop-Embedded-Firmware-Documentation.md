# Design Paradigms

### _Single Microcontroller_

* [STM32F767ZI](http://www.st.com/en/microcontrollers/stm32f767zi.html), [STM32 Nucleo 144](http://www.st.com/en/evaluation-tools/nucleo-f767zi.html) Development Platform

### _From-scratch Firmware_ 

Toolchain:

* [arm-none-eabi-gcc](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
* [make](https://www.gnu.org/software/make/)
* [Ubuntu Gnome 16.04 LTS](https://ubuntugnome.org/)

Makefile flexibility allows for `make install` re-flashing. All compiler arguments and linker script entries are intentional, no aspect of the build process is abstracted away.

![Badgerloop Logo](http://imgur.com/a/Ppd9w)
### _Non-blocking I/O_
