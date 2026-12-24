# rattle-std

What programs in [Rattle](https://github.com/anthropics/rattle) need of Linux and its library doesn't have: starting
other processes, waiting for them, ending them, and fencing in which files they read and change. The network and the signals to other processes stay open. The unit `base64` turns bytes into text and back.
The unit `dates` writes moments in the RFC 3339 and HTTP date forms GitHub uses and reads them back.
The unit `chance` gives values for tests to try far beyond the cases an author thought of, the same values for the same seed.
The unit `json` reads JSON text into values and writes values as JSON text.
The unit `shake` gives SHAKE128 and SHAKE256, turning bytes into as many other bytes as one asks for.

Every path through the code is taken by a test or excluded for a reason, every function is proved, and every
requirement in `spec/requirements.txt` has a test that a judge found to test it. What is taken on trust is Rattle itself, with its library and the patch below, what the unit `linux` declares of Linux's calls, and the reasons in `spec/exclusions.txt`. The repository is kept by luci.rt, which measures all this before it accepts a
change. `docs/reference.md` lists the requirements and `docs/rules.md` the rules.

The unit `mldsa` gives signatures that hold against quantum computers, ML-DSA-87 of FIPS 204.
The unit `rs256` makes the signature with which a program logs in at GitHub as an App, and nothing that has to be believed for longer than minutes should rest on it.
RSA falls to a large quantum computer, so this unit is for logins that live for minutes, and what has to be believed for longer is signed with `mldsa`.
Neither of the two is hardened against somebody who can measure how long signing takes.

## Build with it

A program that uses `linux` or `process` needs a compiler that knows imports named `linux.CALL`. The other seven units need no patch.
`compiler/linux-calls.patch` brings them to Rattle. It is made for commit `3237c1496` of
https://github.com/anthropics/rattle, and applies there without a message: run
`git apply PATH/compiler/linux-calls.patch` in a checkout, then build the compiler as `rattle/README.md` of that checkout says below `Building from source`. That takes four to six hours on 12 cores with 32 GiB of memory, and the compiler is then `rattle/build/rattle`.

The link makes the few instructions of each call itself, so a program that imports nothing else needs no C library,
no C compiler and no image. That holds for `rattle build`. An incremental build, `rattle build -O3` and a verdict with no image refuse these calls.

A program names the units' sources itself, in the order of `UNITS`, so that each stands behind those that it uses. This builds `main.rt` with the unit `dates`. RATTLE is the folder `rattle` of the checkout and STD the folder of this repository:

    crates='' below=''
    add() { crates="$crates $1=$2$below"; below="$below,$1"; }
    for name in core os access heap global alloc std; do add $name RATTLE/library/$name/src/lib.rt; done
    for name in dates; do add $name STD/units/$name/src/lib.rt; done
    add main main.rt
    RATTLE/build/rattle build --unproved --library-crates core,os,access,heap,global,alloc,std \
        --crate-name main --output main $crates

For other units their names stand in the place of `dates`, in the order of `UNITS`. Such a build checks no proof.

The patch has been built together with two more changes that only measuring needs: lists of all paths, and programs
that record which of them they take. On the released commit alone it has been applied, but not built.

`luci.rt` measures with those two changes. Nobody needs them to use the units.

Licensed under the Apache License 2.0, see LICENSE.
