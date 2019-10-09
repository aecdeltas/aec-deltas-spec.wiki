# Security
Security is of paramount importance for the AEC Deltas project since the kind of information being exchanged between architects, designers, engineers and contractors is often sensitive in nature. What is more, there are instances where access to certain types of data might be restricted only to a few select companies/individuals such as the CCTV cameras package, security doors, etc.

From a security standpoint, we need to consider three main requirements of the delta collaboration:
* **Authentication** - The ability to verify the source of the delta;
* **Integrity** - The ability to verify that the delta has not been altered during transmission;
* **Non-repudiation** - The ability to prevent the author from ever denying that they originated the delta.

Meeting these base requirements will ensure that each delta can be safely processed, it can be attributed to its respective author and the users of the system can be sure it has not been tampered with.

## Encryption
A lot of inspiration has been taken from existing messaging and e-mail protocols. For our purposes, we propose the use of the [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) hashing via [OpenSSL](https://www.openssl.org/). MongoDB provides crypto utilities natively, however, those rely on symmetric encryption with a single key which would not be suitable for our use case, see https://docs.mongodb.com/stitch/functions/utilities/#utils-crypto for details. Each system user, also known as an actor, will establish a secure [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) connection with the [HTTPS](https://en.wikipedia.org/wiki/HTTPS) protocol and the centralised server in order to exchange individual deltas but also communicate via the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) [API](https://en.wikipedia.org/wiki/Application_programming_interface) end-points.

### Required Components
The main components of the security layer of the system are as follows:
* **Digital signature.** Each delta will be digitally signed in order to validate its authenticity and integrity.
* **Public-private key pairs.** Each actor within the system will distribute their public key in order for the other actors to validate the digital signatures of the deltas.
* **Transport Security Layer (TLS) connection.** Secure network connection for delta exchange between the actors.

Each delta will be accompanied by a digital signature which hashes the contents of the payload using an asymmetric private-key in order to validate the author of the delta and the integrity of the message. A central server will then store the respective deltas in order of receiving them so as to provide an independent audit trail of changes over time. Pushing a new delta will automatically trigger the creation of a new incremental revision within the system.

In order to obtain a public-private key certificate, there are readily-available and free to use certificate authorities such as https://letsencrypt.org Another solution to consider is a distributed cloud storage system [EdgeFS](http://edgefs.io) which provides high throughout with on-write automatic synchronisation across geographically distributed locations.

## User Authentication

* Speckle - ocid openconnect
* BHoM - LDAP Toolkit (not yet implemented)
* 3D Repo - Custom + API keys

Email address is a unique identifier

Active directory is the base system for authentication.

## BHoM
Encryption is currently possible, however, user authentication is not implemented yet. One approach is to implement Speckle Works user authentication system for temporary verification of users using cookie based authentication: https://speckleworks.github.io/SpeckleSpecs/#userlogin

Currently used as a local application
Aim to use via socket toolkit between different machines

## Speckle Works

## 3D Repo

TODO: Jozef to draw a diagram

# Authorship Verification
User and machine name
IP address, user name and password 
Server: project reference

There are two options for verification of authorship:
1. Digital signature SSL encryption of individual streams/deltas
1. Relying on single sign-on provider
