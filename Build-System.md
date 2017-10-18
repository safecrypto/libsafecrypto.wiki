Autotools is used as the build system to create distributable packages and for users to create the libsafecrypto library, example executables and run automated tests. **Build systems must have pkg-config, autoconf, autoconf-archive, automake, libtool, doxygen and texlive installed.**

The build system can build the design documentation (coding rules and SAD) and package it into the distributable using an optional configure switch if the Doxygen tool is present.

	./configure --enable-design-doc

Unit tests are optionally built and executed if the GNU check tool is detected. All distributable packages are verified using automated unit tests. Unit tests can also be executed manually using the check target.

	make check

Functional tests currently exist for BLISS-B and the test algorithm known as Hello World. The Hello World functional test serves as a simple example of how the libsafecrypto API operates. The BLISS-B functional test performs a stress test of the library in performing 16384 BLISS-B key generation, signature and verification operations whilst measuring performance and randomly corrupting both the message and signature. Functional tests are executed as part of the automated build process and must pass otherwise the build will fail in its entirety.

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