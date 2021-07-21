## Overview
The top-level readme lacks references for the docker build environment.

## Build
```bash
lean-static-gpg$ make image

lean-static-gpg$ docker build -t "lean-static-gpg" .
```

## Test
```bash
lean-static-gpg$ make run

lean-static-gpg$ docker run -it --rm --init "lean-static-gpg" --version
```

Output:
```
gpg (GnuPG) 2.3.1
libgcrypt 1.9.2
Copyright (C) 2021 Free Software Foundation, Inc.
License GNU GPL-3.0-or-later <https://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.

Home: //.gnupg
Supported algorithms:
Pubkey: RSA, ELG, DSA, ECDH, ECDSA, EDDSA
Cipher: IDEA, 3DES, CAST5, BLOWFISH, AES, AES192, AES256, TWOFISH,
        CAMELLIA128, CAMELLIA192, CAMELLIA256
AEAD: EAX, OCB
Hash: SHA1, RIPEMD160, SHA256, SHA384, SHA512, SHA224
Compression: Uncompressed, ZIP, ZLIB, BZIP2
```

## Extract Files
To a local directory (./gnupg):
```bash
docker create --name "lean-static-gpg" "lean-static-gpg"
docker cp "lean-static-gpg:/gnupg" "gnupg"
docker rm --name "lean-static-gpg"
```

Test extracted files:
```
docker run -it --rm --volume "${PWD}/gnupg:/gnupg" "ubuntu"

root@...:/# ls -l /gnupg/bin
-rwxr-xr-x 1 root root ... gpg
-rwxr-xr-x 1 root root ... gpg-agent
...

root@...:/# /gnupg/bin/gpg --version
```

Basic usage:
```
docker run -it --rm --volume "${PWD}/gnupg:/gnupg" --volume "${PWD}/files:files" "ubuntu"
```

