
# Code Signing

## Background:

Trust the published code via Internet?
Packaged software via DVD, USB, etc uses branding and trusted sales outlet
Browser only warn downloaded data. no code verification.
How to make internet a reliable medium of distribution of software???


## Ensuring Integrity & Authenticity

Ensure:
- Authenticity: users know where the code originated.
- Integrity: Verify code hasn't been tampered since its publication.

### MS Authenticode: (digital signature format)
Coupled with an infrastructure of trusted entities to provide reliability of software source code.
Developer include information about themselves and their code with their program via digital signature.
Authenticode doesn't guarantee code is safe to run. 
It only let users know that the publisher is participating in the trusted entities.
Relies on PKCS#7 standard to sign executable code for supported file format (e.g. PE files)
Authenticode only ensure Code Integrity (i.e. ensures detection of executable code modification), but not File Integrity (not detecting modification outside of the executable code of the file).
It sign original content including executable code of the file with a signatures and timestamp. 


## Digital Signatures
Distribute data and assure recipients that it does indeed come from you.

> TODO: More from https://msdn.microsoft.com/en-us/library/ms537361(v=vs.85).aspx

# Personal Information Exchange

> TODO: More from https://msdn.microsoft.com/en-us/windows/hardware/drivers/install/personal-information-exchange---pfx--files

> TODO: Certutil: https://technet.microsoft.com/en-us/library/cc732443(v=ws.11).aspx


# Reference:
https://msdn.microsoft.com/en-us/library/ms537361(v=vs.85).aspx