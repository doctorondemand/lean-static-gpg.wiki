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

lean-static-gpg$ docker run -it --rm "lean-static-gpg" --version
```
