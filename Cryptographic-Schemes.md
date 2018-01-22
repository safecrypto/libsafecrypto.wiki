[![N|Solid](https://www.safecrypto.eu/wp-content/uploads/2016/08/SAFEcrypto_WP_Header-340x150-300x133.png)](https://www.safecrypto.eu/)
# SAFEcrypto WP6

The SAFEcrypto project was created to both develop and evaluate a new generation of practical, robust, and physically secure post-quantum cryptographic functions. The _libsafecrypto_ software library has been developed to implement the lattice-based constructions identified in WP4 of the SAFEcrypto project. This page describes the performance of the lattice-based algorithms that have been evaluated to date.

The cryptographic primitives are classified into four groups: _signatures, key encapsulation mechanisms, encryption_ and _identity-based encryption_.

__[Unless otherwise stated, all figures were obtained from an Intel i7 6700 @ 3.4 GHz, Linux Mint 18.3, hyperthreading and speedstep disabled, i.e. single-threaded performance from a process running on a CPU with 4 active cores operating at 3.7 GHz with the Linux performance governor enabled.]__

## Signatures

A comparison (operations per second) of the signature schemes implemented in libsafecrypto in terms of how fast the can generate a signature, verify that signature and create a key pair.
[[sig_speed.jpg|alt=speed]]

This graph compares the RAM/ROM usage of the signature schemes. It should be noted that the ENS and DLP schemes also require a large block of memory for storage and manipulation of the private key (not shown).
[[sig_memory.jpg|alt=memory]]

A comparison of the sizes of the signature, public key and private key is shown below.
[[sig_size.jpg|alt=size]]

To illustrate the potential of Lattice-based cryptography the following graph compares the performance of the Lattice-based signature schemes in libsafecrypto in comparison to classical schemes within OpenSSL, namely RSA, DSA and ECDSA. While ECDSA with a security strength of 256 bits can maintain comparable performance with the BLISS-B and Dilithium schemes when signing messages, none of the classical schemes compares favorably when verifying those messages. Of course, the LBC schemes also offer quantum-safe security.
[[openssl_comparison.jpg|alt=size]]

### BLISS-B Signature Scheme

[BLISS-B](https://eprint.iacr.org/2014/874.pdf) is a lattice-based signature scheme based on the hardness of a variant of the NTRU problem. Compact signature sizes are achieved using a Gaussian distribution that permits lossless compression. However, the use of Gaussian sampling is considered an implementation weakness as it leads to side-channel attacks, therefore requiring countermeasures. Work is now being undertaken to attack Bliss and, although successful side-channel attacks at the implementation level have been claimed, thus far Bliss-B remains secure (e.g. https://eprint.iacr.org/2017/490 claims strongSwan BLISS-B is vulnerable although while the work is valuable and interesting the attack is impractical as they must recompile strongSwan with debug symbols enabled).

Vadim Lyubashevsky has stated that BLISS was not designed to be quantum secure - although it has been popular and is used as a post-quantum scheme, e.g. it has been integrated into strongSwan IPSec and is advertised as a post-quantum secure scheme.

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) <sup>1</sup> | Public Key Length (bits) | Message Length (bits) <sup>1</sup> | KeyGen (op/sec) | Sign (op/sec) <sup>2</sup> | Verify (op/sec) <sup>2</sup> |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 128 | 2048 (~1640)) | 7168 | 7888 (~6109) | 16287 | 3895 (~3803) | 46758 (~23902) |
| 2 | 128 | 2048 (~1640) | 7168 | 7376 (~5929) | 16339 | 2863 (~2802) | 50124 (~25180) |
| 3 | 160 | 3072 (~1984) | 7168 | 7952 (~6440) | 14714 | 3621 (~3463) | 47530 (~21158) |
| 4 | 192 | 3072 (~2136) | 7168 | 8544 (~6919) | 14125 | 3189 (~3071) | 37466 (~18461) |

_<sup>1</sup> Huffman compression coded bit size is denoted in brackets_

_<sup>2</sup> Huffman compression operations/second is denoted in brackets_

#### Pros
* Popular and well studied
* Efficient performance
* Relatively compact signatures
#### Cons
* BLISS-B has not been submitted to the NIST competition
* Requires a Gaussian distribution (side-channel vulnerabilities)

### Dilithium

[Dilithium](https://eprint.iacr.org/2017/633.pdf) is based on the Module-LWE ([Albrecht and Deo](https://eprint.iacr.org/2017/612.pdf)) and Module-SIS ([Langlois](http://perso.ens-lyon.fr/damien.stehle/downloads/MSIS.pdf)) problems. The implementation is estimated to be slightly more complex than BLISS-B and involves many of the same operations, however the rounding and mapping functions are more involved.

There is a variant of the scheme called __Dilithium-G__ that attempts to exploit the compression offered by Gaussian sampling, although it appears to have been largely abandoned due to its use of Gaussian distributions. Although it offers a relatively more efficient and compact signature size that could be of use in those areas in which side-channel attacks are not considered a vulnerability.

__NOTE: The SAFEcrypto Dilithium-G implementation currently does not implement one of the security checks in the signature - how to implement this functionality requires further work.__

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) | Public Key Length (bits) | Message Length (bits) | KeyGen (op/sec) | Sign (op/sec) | Verify (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 58 | 23040 | 7168 | 11184 | 28463 | 4224 | 19440 |
| 1 | 100 | 30976 | 9472 | 16450 | 17501 | 2215 | 12668 |
| 2 | 138 | 38912 | 11776 | 21784 | 11442 | 1442 | 8813 |
| 3 | 174 | 44032 | 14080 | 27064 | 8179 | 1570 | 6508 |

#### Pros
* Dilithium has been submitted to the NIST competition
* Scalable design
#### Cons
* Memory consumption is high
* Signatures are relatively large

### Ring-TESLA

Based on the [R-LWE problem](https://eprint.iacr.org/2012/230.pdf). This scheme has been revised a number of times after the discovery of security flaws related to the choice of parameter set. It has perhaps now been abandoned as it has evolved into a new scheme named [qTESLA](https://tesla.informatik.tu-darmstadt.de/de/tesla/) that was submitted to the NIST call for post-quantum cryptography (see submission archive [here](https://tesla.informatik.tu-darmstadt.de/fileadmin/user_upload/Group_TESLA/qTESLA_NIST_submission_11.30.2017.zip)).

| Parameter Set | Security | Private Key Length (bits) | Public Key Length (bits) | Message Length (bits) | KeyGen (op/sec) | Sign (op/sec) | Verify (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 80 | 12288 | 24576 | 12800 | 1065 | 5213 | 19537 |
| 1 | 128 | 13824 | 26624 | 13824 | 4946 | 5330 | 19090 |

#### Pros
* Revised and improved a number of times, leading to the qTesla scheme
#### Cons
* Found vulnerable and modified after a number of weaknesses were discovered
* Requires a Gaussian distribution (side-channel vulnerabilities)
* Relatively large ROM requirements for lookup tables

### École Normale Supérieure (ENS)

["The Whole is Less than the Sum of its Parts: Constructing More Efficient Lattice-based AKEs"](https://eprint.iacr.org/2016/435.pdf) describes a hash-and-sign signature scheme and a KEM used to compose an AKE scheme. Both of these schemes are based on the hardness of the NTRU problem.

This scheme requires significant RAM and processing power to generate signatures, however the signatures are very compact and verification is simple and fast.

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) <sup>1</sup> | Public Key Length (bits) | Message Length (bits) <sup>1</sup> | KeyGen (op/sec) | Sign (op/sec) <sup>2</sup> | Verify (op/sec) <sup>2</sup> |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | <128 | 15360 (~14440) | 7168 | 7167 (~6143) | 0.54 | 266 (~269) | 19854 (~15744) |
| 1 | >128 | 30720 (~26832) | 14336 | 14336 (~12286) | 0.086 | 65 (~66) | 4465 (~3831) |

_<sup>1</sup> Huffman compression coded bit size is denoted in brackets_

_<sup>2</sup> Huffman compression operations/second is denoted in brackets_

#### Pros
* Verification is efficient in terms of performance and memory requirements
* Signatures are relatively small
#### Cons
* Requires a Gaussian distribution (side-channel vulnerabilities)
* Very large server side memory requirements
* Keys and signatures are complex and time-consuming to generate

### Ducas-Lyubashevsky-Prest (DLP)

Essentially, the implementation of this signature scheme is identical to the ENS scheme but uses different parameter sets. Due to the argument in this paper that the security can be maintained with lower modulus values it generates smaller keys and signatures. This results in a scheme that offers the smallest signatures for any given security strength compared to any other Lattice-based scheme implemented in SAFEcrypto.

__NOTE: The security arguments in this paper and the ENS paper appear to be contradictory__

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) <sup>1</sup> | Public Key Length (bits) | Message Length (bits) <sup>1</sup> | KeyGen (op/sec) | Sign (op/sec) <sup>2</sup> | Verify (op/sec) <sup>2</sup> |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 80 | 7680 (~7368) | 3328 | 3328 (~2816) | 3.6 | 732 (737) | 66430 (42951) |
| 1 | 192 | 15360 (~14464) | 7168 | 7168 (~6143) | 0.17 | 268 (264) | 19712 (15573) |

_<sup>1</sup> Huffman compression coded bit size is denoted in brackets_

_<sup>2</sup> Huffman compression operations/second is denoted in brackets_

#### Pros
* Verification is efficient in terms of performance and memory requirements
* Signatures are relatively small (smallest of all compared Lattice-based schemes)
#### Cons
* Requires a Gaussian distribution (side-channel vulnerabilities)
* Very large server side memory requirements
* Keys and signatures are complex and time-consuming to generate


## Key Encapsulation Mechanism (KEM)

[[kem_comparison.jpg|alt=kems]]

### École Normale Supérieure (ENS) KEM

[The Whole is Less Than the Sum of Its Parts](https://eprint.iacr.org/2016/435) KEM, referred to here as the ENS KEM, is based on the hardness of the NTRU problem. This KEM utilizes a trap-door function where a message can be retrieved from a signature only when in possession of the private key.

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) <sup>1</sup> | Public Key Length (bits) | Message Length (bits)  | KeyGen (op/sec) | Encapsulate (op/sec) | Decapsulate (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 |  | 2560 | 7168 | 7680 | 7730 | 43925 | 39667 |
| 1 |  | 2560 | 7168 | 7680 | 7751 | 22252 | 19809 |
| 2 |  | 5120 | 14336 | 15360 | 2981 | 11101 | 8902 |
| 3 |  | 5120 | 14336 | 15360 | 3006 | 7470 | 5742 |

#### Pros
* Small private keys
* High performance
#### Cons
* Relatively high memory usage for key generation

### Kyber

The [CRYSTALS Kyber paper](https://eprint.iacr.org/2017/634.pdf) describes a CPA-secure (chosen plaintext attack) encryption algorithm, and uses that as a basis to develop a CCA-secure (chosen ciphertext attack) KEM. Its security is based on the hardness of Module-LWE ([Albrecht and Deo](https://eprint.iacr.org/2017/612.pdf)). The scheme has a matrix construction with dimensions that vary with the parameter set, making it linearly scalable with security and lends to compact implementation. However, it is relatively expensive in terms of RAM consumption as security increases towards the "paranoid" level.

__NOTE: Further optimisation, particularly a parallelised XOF, is required to improve performance in the libsafecrypto implementation.__

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) <sup>1</sup> | Public Key Length (bits) | Message Length (bits)  | KeyGen (op/sec) | Encapsulate (op/sec) | Decapsulate (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 |  | 8192 | 5888 | 6912 | 37757 | 20050 | 17389 |
| 1 |  | 12032 | 8704 | 9728 | 23448 | 8317 | 7249 |
| 2 |  | 14848 | 11520 | 12544 | 16857 | 4724 | 4127 |

__NOTE: Requires further optimisation of high-level KEM algorithm__

#### Pros
* Fast Key generation
* Relatively low message sizes
* Submitted to the NIST competition
#### Cons

## Encryption

[[enc_comparison.jpg|alt=encryption]]

### Ring learning with errors (RLWE)

This is a basic RLWE-based scheme that can be attributed to [Peikert](https://eprint.iacr.org/2014/070.pdf) and [Peikert, Lyubashevsky and Regev](https://eprint.iacr.org/2012/230.pdf). It can be used to construct a KEM.

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) | Public Key Length (bits) | Message Length (bits)  | KeyGen (op/sec) | Encrypt (op/sec) | Decrypt (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 |  | 3328 | 6656 | 6656 | 41766 | 19511 | 156823 |
| 1 |  | 7168 | 14336 | 14336 | 20636 | 6538 | 52833 |

#### Pros
* Simple and fast
* Kyber has been submitted to the NIST competition
#### Cons
* Requires a Gaussian distribution (side-channel vulnerabilities)


### Kyber Encryption

This is the underlying encryption algorithm used by the [Kyber KEM](#kyber) (see above).

#### Performance Characteristics

| Parameter Set | Security | Private Key Length (bits) | Public Key Length (bits) | Message Length (bits)  | KeyGen (op/sec) | Encrypt (op/sec) | Decrypt (op/sec) |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 |  | 2048 | 5888 | 6400 | 38104 | 33309 | 92353 |
| 1 |  | 3072 | 8704 | 9216 | 23557 | 13476 | 39757 |
| 2 |  | 3072 | 11520 | 12032 | 16798 | 7461 | 23241 |

#### Pros
* Relatively good performance that scales well as security is increased
* Kyber has been submitted to the NIST competition
#### Cons


## Identity Based Encryption (IBE)

### Ducas-Lyubashevsky-Prest (DLP)

[Ducas-Lyubashevsky-Prest IBE](https://eprint.iacr.org/2014/794.pdf), a [GPV-based scheme](https://people.csail.mit.edu/vinodv/GentryPeikertV-STOC2008.pdf) using a distribution over NTRU lattices. The GPV algorithm describes how to use a short trap-door basis to generate short lattice vectors and keep the trap-door secret.

A master key is created in a compute intensive algorithm involving multiple-precision integer arithmetic and consists of a matrix of 4N^2 words (i.e. 4MB with N=512 80-bit security and IEEE 754 32-bit float types), so KeyGen/Extract are not suitable for microcontroller devices. The master key is used to Extract user keys that are (securely) distributed for decryption purposes. To encrypt only the public identity is required, although authentication is not considered and is beyond the scope of IBE.

The Encrypt/Decrypt process is reasonably lightweight, amounting to some lattice arithmetic (a few NTT/INTT, multiplication, addition) and a k-function mapping of a lattice to a byte stream (e.g. a random oracle composed of a hash/AES or a XOF).

#### Performance Characteristics

| Parameter Set | Security | Master Key Length (bits) <sup>1</sup> | Public Key Length (bits) | User Key Length (bits)  | Message Length (bits) <sup>1</sup> | KeyGen (op/sec) | Extract (op/sec) | Encrypt (op/sec) <sup>2</sup> | Decrypt (op/sec) <sup>2</sup> |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 |  | 27648 | 11776 | 9216 | 14336 | 0.354 | 482 | 22699 | 57354 |
| 1 |  | 27648 | 12288 | 9216 | 14848 | 0.345 | 485 | 22705 | 57768 |
| 2 |  | 29696 | 13312 | 9728 | 15360 | 0.318 | 488 | 19890 | 42386 |
| 3 |  | 51200 | 23552 | 17408 | 29696 | 0.056 | 125 | 9873 | 21257 |
| 4 |  | 51200 | 24576 | 17408 | 29696 | 0.033 | 122 | 9859 | 21162 |
| 5 |  | 59392 | 26624 | 19456 | 31744 | 0.03 | 124 | 9881 | 21307 |

_<sup>1</sup> Huffman compression coded bit size is denoted in brackets_

_<sup>2</sup> Huffman compression operations/second is denoted in brackets_

#### Pros
* Encrypt/Decrypt performance is relatively good (reduces to XOR operations with a random oracle), i.e. client side implementation is low cost
* A relatively new cryptographic primitive, IBE has new potential applications
#### Cons
* IBE not considered for the NIST competition
* KeyGen and Extract are very expensive in terms of computation and memory consumption, i.e. server side is high cost
* Practical use of IBE is currently limited
