# FAQ

1. [How do I cross compile for ARM?](#1-how-do-i-cross-compile-for-arm)
2. [How do I build a 32-bit library on a 64-bit Intel system?](#2-how-do-i-build-a-32-bit-library-on-a-64-bit-intel-system)

## 1. How do I cross compile for ARM?
Ensure that you have a cross-compilation toolchain available and the _bin_ directory of the toolchain is added to your _PATH_ variable, for example:

        TOOLCHAIN=/usr/compilers/gcc-arm-xxx-xxx

As tests can't be natively executed they must be disabled using the _--without-tests_ switch.

When executing the configure script provide the following switches for a Cortex-A8:

	./configure --host=arm-linux-gnueabi --prefix=$TOOLCHAIN --without-tests
		CFLAGS="-march=armv7-a -mtune=cortex-a8 -O2"

The following bash commands will configure an environment variable for the toolchain path and create a baremetal library for use on an embedded ARM Cortex-M4 system:

        ./configure --host=arm-none-eabi --prefix=$TOOLCHAIN --without-tests --disable-multithreading
                CFLAGS="-mcpu=cortex-m4 -mthumb -mfpu=neon -O2 -falign-functions=16 -ffunction-sections
                -fdata-sections --specs=nosys.specs"


## 2. How do I build a 32-bit library on a 64-bit Intel system?

Ensure that the following packages are installed:
* gcc-multilib
* g++-multilib
* libc6-dev-i386

When executing the configure script provide the following switches:

	./configure --host=i686-linux-gnu CFLAGS=”-O2 -m32”
		LDFLAGS=-m32 –without-tests
