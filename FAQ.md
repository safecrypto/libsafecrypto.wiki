# FAQ

1. [How do I cross compile for ARM?](#1-how-do-i-cross-compile-for-arm)
2. [How do I build a 32-bit library on a 64-bit Intel system?](#2-how-do-i-build-a-32-bit-library-on-a-64-bit-intel-system)
3. [How do I debug the library?](#3-how-do-i-debug-the-library)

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

    ./configure --host=i386-linux-gnu CFLAGS="-O2 -m32" LDFLAGS=-m32 CXXFLAGS=-m32 --without-tests

## 3. How do I debug the library?

To enable debug symbols simply supply the correct compiler flag when running the configure script, additionally the optimization level may be reduced in order to interpret the compiled executable more easily in the debugger. For example with gcc:

    ./configure CFLAGS="-g -O1"

In addition a log file is produced by the library if the preprocessor macro _DEBUG_ is defined. This log file contains  detailed information about the operation of the various cryptographic schemes to allow their operation to be traced.

    ./configure CPPFLAGS="-DDEBUG"

In order to produce the same result every time any test executable is run it is necessary for the RNG used within the library to generate the same random sequence. This can be facilitated by enabling the _SC_FLAG_1_CSPRNG_USE_CALLBACK_RANDOM_ option flag when instantiating the library and supplying a callback function to supply random entropy using the _safecrypto_entropy_callback()_ API function. When configured in this manner the random entropy used to initialize all RNG's is supplied by the callback function. Therefore if the entropy source supplied by this callback function is a known sequence the library will generate an identical random number sequence every time it is executed, hence the same keys, signatures, encryption, etc/ will occur every time.