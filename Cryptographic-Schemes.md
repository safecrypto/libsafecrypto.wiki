[![N|Solid](https://www.safecrypto.eu/wp-content/uploads/2016/08/SAFEcrypto_WP_Header-340x150-300x133.png)](https://www.safecrypto.eu/)
# SAFEcrypto WP6

## Signatures


### BLISS-B Signature Scheme

[BLISS-B](https://eprint.iacr.org/2014/874.pdf) is a lattice-based signature scheme based on the hardness of a variant of the NTRU problem. Compact signature sizes are achieved using a Gaussian distribution that permits lossless compression. However, the use of Gaussian sampling is considered an implementation weakness as it leads to side-channel attacks, therefore requiring countermeasures. Work is now being undertaken to attack Bliss and, although successful side-channel attacks at the implementation level have been claimed, thus far Bliss-B remains secure (e.g. https://eprint.iacr.org/2017/490 claims strongSwan BLISS-B is vulnerable although while the work is valuable and interesting the attack is impractical as they must recompile strongSwan with debug symbols enabled).

Vadim Lyubashevsky has stated that BLISS was not designed to be quantum secure - although it has been popular and is used as a post-quantum scheme, e.g. it has been integrated into strongSwan IPSec and is advertised as a post-quantum secure scheme.

Performance Characteristics:
  Memory
  Computation Cost
  Key Length
  Message Length
  Pros
  Cons


### Dilithium/Dilithium-G

[Dilithium](https://eprint.iacr.org/2017/633.pdf) is based on the Module-LWE ([Albrecht and Deo](https://eprint.iacr.org/2017/612.pdf)) and Module-SIS ([Langlois](http://perso.ens-lyon.fr/damien.stehle/downloads/MSIS.pdf)) problems. The implementation is estimated to be slightly more complex than BLISS-B and involves many of the same operations, however the rounding and mapping functions are more involved.

There is a variant of the scheme called Dilithium-G that attempts to exploit the compression offered by Gaussian sampling, although it appears to have been largely abandoned due to its use of Gaussian distributions. Although it offers a relatively more efficient and compact signature size that could be of use in those areas in which side-channel attacks are not considered a vulnerability.

__NOTE: The SAFEcrypto Dilithium-G implementation currently does not implement one of the security checks in the signature - how ti implement this functionality requires further work.__


### Ring-TESLA

Based on the [R-LWE problem](https://eprint.iacr.org/2012/230.pdf). This scheme has been revised a number of times after the discovery of security flaws related to the choice of parameter set. It has perhaps now been abandoned as it has evolved into a new scheme named [qTESLA](https://tesla.informatik.tu-darmstadt.de/de/tesla/) that was submitted to the NIST call for post-quantum cryptography (see submission archive [here](https://tesla.informatik.tu-darmstadt.de/fileadmin/user_upload/Group_TESLA/qTESLA_NIST_submission_11.30.2017.zip)).


### École Normale Supérieure (ENS)

["The Whole is Less than the Sum of its Parts: Constructing More Efficient Lattice-based AKEs"](https://eprint.iacr.org/2016/435.pdf) describes a hash-and-sign signature scheme and a KEM used to compose an AKE scheme. Both of these schemes are based on the hardness of the NTRU problem.

This scheme requires significant RAM and processing power to generate signatures, however the signatures are very compact and verification is simple and fast.


### Ducas-Lyubashevsky-Prest (DLP)

Essentially, the implementation of this signature scheme is identical to the ENS scheme but uses different parameter sets. Due to the argument in this paper that the security can be maintained with lower modulus values it generates smaller keys and signatures. This results in a scheme that offers the smallest signatures for any given security strength compared to any other Lattice-based scheme implemented in SAFEcrypto.

__NOTE: The security arguments in this paper and the ENS paper appear to be contradictory__


## Key Encapsulation Mechanism (KEM)

### École Normale Supérieure (ENS) KEM

### Kyber

The [CRYSTALS Kyber paper](https://eprint.iacr.org/2017/634.pdf) describes a CPA-secure (chosen plaintext attack) encryption algorithm, and uses that as a basis to develop a CCA-secure (chosen ciphertext attack) KEM. Its security is based on the hardness of Module-LWE ([Albrecht and Deo](https://eprint.iacr.org/2017/612.pdf)). The scheme has a matrix construction with dimensions that vary with the parameter set, making it linearly scalable with security and lends to compact implementation. However, it is relatively expensive in terms of RAM consumption as security increases towards the "paranoid" level.

__NOTE: Further optimisation, particularly a parallelised XOF, is required to improve performance.__

## Encryption

### Ring learning with errors (RLWE)
Where/who is RLWE attributed to? Multiple versions seem to exist...


### Kyber Encryption

This is the underlying encryption algorithm used by the [Kyber KEM](#kyber) (see above).


## Identity Based Encryption (IBE)

### Ducas-Lyubashevsky-Prest (DLP)

[Ducas-Lyubashevsky-Prest IBE](https://eprint.iacr.org/2014/794.pdf), a [GPV-based scheme](https://people.csail.mit.edu/vinodv/GentryPeikertV-STOC2008.pdf) using a distribution over NTRU lattices. The GPV algorithm describes how to use a short trap-door basis to generate short lattice vectors and keep the trap-door secret.

A master key is created in a compute intensive algorithm involving multiple-precision integer arithmetic and consists of a matrix of 4N^2 words (i.e. 4MB with N=512 80-bit security and IEEE 754 32-bit float types), so KeyGen/Extract are not suitable for microcontroller devices. The master key is used to Extract user keys that are (securely) distributed for decryption purposes. To encrypt only the public identity is required, although authentication is not considered and is beyond the scope of IBE.

The Encrypt/Decrypt process is reasonably lightweight, amounting to some lattice arithmetic (a few NTT/INTT, multiplication, addition) and a k-function mapping of a lattice to a byte stream (e.g. a random oracle composed of a hash/AES or a XOF).

