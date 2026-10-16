Encryption:
Mainly used to protect confidentiality of data but that’s not its only purpose. 
Can be used for integrity + authentication
Where are some places/items which we’ve seen use encryption?
1. 2FA
2. HTTPS
3. Piglatten

Cryptography is the process of converting plain readable text (plaintext) into a secret unreadable text, called ciphertext
The encryption & decryption process is performed using mathematical algorithms and digital keys.

Most algorithm schemes work on either Transposition or Substitution ciphers, or in most modern algorithms, a mix of both.
Transposition-->Bits/Bytes/Characters moved to another location (ergo transported)
Substitution-->Bits/Bytes/Characters substituted for other Bits/Bytes/Characters

There are 3 types of cryptographic algorithms:
Symmetric   Asymmetric  Hash Functions

Symmetric Encryption Uses ONE Key:
Symmetric Encryption has one key which is used to ENCRYPT and DECRYPT.
Example: Caesar Cipher - The key is the amount of times a letter shifts In the alphabet.
Two Modes of Symmetric Encryption:
Stream → encrypting data bit by bit
Block → encrypting data block by block

Popular Symmetric Algorithms:
Stream: RC4, There are others, but this is the most popular,
Block: DES, 3DES, AES, IDEA, RC5, Blowfish

Symmetric Main Issues:
Key Management & Distribution & Authentication: If the one key becomes compromised, then all data attached loses confidentiality.
Solution: Key Distribution Center (KDC)

Asymmetric Encryption Uses TWO Keys:
Although mathematically similar, two separate keys are generated.
One key is Public: this key can be freely shared with everyone. 
One key is Private: this key needs to be kept secret at all costs.
When one key encrypts, then only the other key can decrypt & vice versa.

Asymmetric Key Crypto(cont.)
Asymmetric in the scope of the CIA Triad:
Confidentiality and authenticity can happen at the same time on the same piece of data.
Encrypt the message with the recipient’s public key - keeps it confidential. Sign it with their own private key - proves authenticity.

Popular Asymmetric Algorithms:
Algorithms Diffie-Hellman RSA (Rivest, Shamir, Adleman) DSA (Digital Signature Algorithm)
Popular uses, SSL/TLS, SSH, PGP, Digitally Signed Documents, Everywhere you see that ‘gold lock’ on a browser

Main Advantages of Public Keys:
There are only 2 different but mathematical related keys.
It is impossible to reverse engineer or uncover the private key with the public key, so there is no fear in sharing public keys.
Public keys allow for Confidentiality and Authenticity.

Public +Private Key Assurance:
How are our keys assured?
Public Key Infrastructure(PKI):
Certification Authorities(CA) issue digital certificates which includes info about the public key.

Analogy
Think of CA’s as a DMV office, which can issue driver licenses:
We must verify DMV info to receive our license
DMV issues a license with our info + expiry date
We use our drivers licenses from access and authentication
Can our driver's license be revoked or renewed or lost
Our digital certs work the same way

Digital Certificates:
Website digital certificates allow for guarantees of identity, and can be viewed on any website.
This digital certificate for Champlain College shows: Identity of certificate owner Validity dates Identity of Issuer

Hash Functions
Uses similar terms: message digest, checksums + One Way Functions ensuring data Integrity:

Popular Hashes
Hashes
MD5 (Message Digest v5)
Its previous versions include MD1, MD2, MD3, MD4
SHA (Secure Hashing Algorithm)
There's quite a few different kinds of SHA hashes
MAC (Message Authentication Code)

Crypto Attacks (Cryptanalysis):
Ciphertext-only
Attacker has only ciphertext & tries to obtain the key
Known-plaintext
Attacker has some plaintext & uses it to get the key
Chosen-plaintext
Attacker uses own plaintext then encrypts it then analyzes to determine key from other ciphertext

Crypto Attacks (cont.):
Some more examples
Brute Force
Attacker has only ciphertext & will user every possible combo to crack the key
Frequency Analysis
Aims to find common patterns within ciphertext








