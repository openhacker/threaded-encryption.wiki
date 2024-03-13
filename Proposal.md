## Proposal
Marty Leisner

March 12, 2024


## Problem Statement

AES encryption in dart is not fast enough.   Encryption should be 1-4G/sec, the flutter app is showing .5-4G/minute.

## Findings

It appears the dart encryption doesn't use the AES-NI HW engine in modern processors (its all in software).
Doing some investigation, there is a 5-20x improvement performance using AES-NI.   openssl uses AES-NI, openssl libcrypto
has been in development for over 20 years and many apps use it (ssh, openvpn).

The dart threading mechanisms use isolates.    A large part of a filesystem encrypting application would interact with the system with 
just open/read/write/close -- it turns out the flutter sample app is doing much more (which is not understood).

## Proposals

It seems an interface to libcrypto is needed.    I don't fully understand the flutter threading model.

### FFI


