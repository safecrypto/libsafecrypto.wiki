## Directory Structure

The principal directory structure of the repository and deliverable package are identical and are as follows:

* bindings - Wrappers interfacing to a number of programming languages
* build_tools - Scripts and executables for automated generation of source code
* docs - All documentation relating to the SAFEcrypto software library
* docker - Dockerfile to create development environment with required dependencies
* include - Public header include files
* m4 - M4 scripts included with project
* src - All software code relating to the library itself
  - schemes      - LBC cryptographic schemes
  - utils        - Common shared mathematical and cryptographic functions
  - unit         - Unit Tests
* test - Test software
  - functional   - Functional Tests
  - kat          - Known Answer Tests
* Makefile.am
* LICENSE
* README
* aminclude.am
* configure.ac
* pre-commit.in
* setup_version.sh.in
* style_info.sh
* style_rules.sh
* version

## Autotools

Autotools is used as the build system to create distributable packages and for users to create the libsafecrypto library, example executables and run automated tests. **Build systems must have pkg-config, autoconf, autoconf-archive, automake, libtool, doxygen and texlive installed.**

__If building in a development environment where the project is cloned from git, it is necessary to execute the script autogen.sh to configure autotools and generate intermediate build scripts:__

        ./autogen.sh

The build system can build the design documentation and package it into the distributable using an optional configure switch if the Doxygen tool is present.

	./configure --enable-design-doc

Unit tests are optionally built and executed if the GNU check tool is detected. All distributable packages are verified using automated unit tests. Unit tests can also be executed manually using the check target.

	make check

Functional tests exist for the various schemes. The Hello World functional test serves as a simple example of how the libsafecrypto API operates. The scheme functional tests perform stress tests of the library in performing key generation, signature and verification operations, encryption/decryption, etc. while measuring performance and randomly corrupting messages to verify correct operation. Functional tests are executed as part of the automated build process and must pass otherwise the build will fail in its entirety.

Various SIMD platform capabilities are detected by the configure script (e.g. MMX, SSE3, AVX2 and ARM NEON). These capabilities are used to create C preprocessor definitions and gcc compilation switches that allow the compiled source code to be optimised. SIMD support can be disabled or enabled using the make --witout-simd and --with-simd configure switches. It should be noted that SIMD support is enabled by default and will enable the gcc automatic loop vectorisation feature.

	./configure --with-simd

Feature | Description
---  | ---
--enable-design-doc | Enable design documentation PDF generation, **default: no**
--enable-code-style-rules | Enable coding style rules in distributable package, **default: no**
--disable-doxygen-doc | Don't generate any doxygen documentation
--enable-doxygen-dot | Generate graphics for doxygen documentation
--enable-doxygen-man | Generate doxygen manual pages
--enable-doxygen-rtf | Generate doxygen RTF documentation
--enable-doxygen-xml | Generate doxygen XML documentation
--enable-doxygen-chm | Generate doxygen compressed HTML help documentation
--enable-doxygen-chi | Generate doxygen seperate compressed HTML help index file
--disable-doxygen-html | Don't generate doxygen plain HTML documentation
--enable-doxygen-ps | Generate doxygen PostScript documentation
--disable-doxygen-pdf | Don't generate doxygen PDF documentation
--without-simd | Do not include SIMD extensions, **default: yes**.<br>The gcc CFLAGS options -mmmx, -msse2, -msse3, -mssse3, -msse41,<br>-mavx, and -mavx2 are set when detected, as are the associated preprocessor<br>definitions HAVE_MMX, HAVE_SSE2, HAVE_SSE3, HAVE_SSSE3, HAVE_SSE41,<br>HAVE_AVX and HAVE_AVX2.<br>Automatic loop unrolling is also enabled whenSIMD instructions are allowed using the<br>gcc switch -ftree-vectorize  and -fopt-info-vec.
--enable-x86-simd | Enable all compile time switches, instruction set detection and preprocessor<br>macros for Intel SIMD instructions, **default:yes**
--enable-arm-neon | Enable all compile time switches, instruction set detection and preprocessor<br>macros for ARM NEON instructions, **default: yes**
-without-tests | Do not build tests, **default: yes**


## Compiled Library

GNU Libtool is used to provide a consistent, portable interface for using _libsafecrypto_ as both a static and a shared library. It removes the necessity to handle different C compilers, library functions and other low level differences between build environments by abstracting the library creation process.

The SAFEcrypto project builds the library using GNU Libtool and places it in the _/libs_ directory at the root level. A single file is visible in this directory called _libsafecrypto.la_ which is simply a libtool script that indicates library filenames, locations and dependencies. A hidden folder is used to store the library files themselves (i.e. _/libs/.libs_) as both a static archive (_libsafecrypto.a_) and a shared library (_libsafecrypto.so.x.x.x_) with associated symbolic links.

When the user issues a command to install the library (e.g. _make install_), it is the contents of the _/libs_ folder that are installed as per the system environment. Once installed libsafecrypto can be used in the same manner as any other system installed libraries. 

## Source Code Distributable

The deliverable package is essentially the same package stored in the version control repository with various scripts present to negate the need for installed Autotools packages.

A gzipped tarball is created by Autotools for distribution and placed in the root directory of the project. This archived file is named _safecrypto-x.x-x.tar.gz_, using the version number to uniquely identify the library.

---

**NOTE: The deliverable package is a source code package, the user must build the libraries and all associated executables.**

The typical process for building the libraries is as follows:

	./configure [OPTIONS]
	make
	sudo make install
