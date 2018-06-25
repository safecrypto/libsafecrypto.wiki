## Bindings
To facilitate rapid integration and deployment of SAFEcrypto as a cryptographic solution a number of bindings have been developed for languages other than C/C++. Currently the following bindings are provided with the distributable package alongside a simple test application:

Language | Location | Name
--- | --- | ---
Python | bindings/python | SAFEcrypto.py
C# | bindings/csharp | SAFEcrypto.cs
C++ | bindings/cpp | SAFEcrypto.cpp/.hpp

## FPGA Demonstration

A branch of the code (enhancement/hw_test) has been created as an initial point for interfacing with an FPGA implementation of a lattice-based scheme. It is envisaged that this interface will be a serial connection to an FPGA demo board, allowing packetised data to be exchanged between the software library and the hardware. A Hardware Abstraction Layer will be created to form the "glue" between the libsafecrypto software library and hardware, allowing an existing software application to transparently switch between hardware and software implementations.