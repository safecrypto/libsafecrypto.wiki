# Source Code Distributable

The deliverable package is essentially the same package stored in the version control repository with various scripts present to negate the need for installed Autotools packages.

A gzipped tarball is created by Autotools for distribution and placed in the root directory of the project. This archived file is named _safecrypto-x.x-x.tar.gz_, using the version number to uniquely identify the library.

---

**NOTE: The deliverable package is a source code package, the user must build the libraries and all associated executables.**

The typical process for building the libraries is as follows:

	./configure [OPTIONS]
	make
	sudo make install
