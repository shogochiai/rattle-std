# rattle-std

What programs in [Rattle](https://github.com/anthropics/rattle) need of Linux and its library doesn't have: starting
other processes, waiting for them, ending them, and fencing them in. The unit `base64` turns bytes into text and back.
The unit `dates` writes moments in the RFC 3339 and HTTP date forms GitHub uses and reads them back.
The unit `chance` gives values for tests to try far beyond the cases an author thought of, the same values for the same seed.
The unit `json` reads JSON text into values and writes values as JSON text.
The unit `shake` gives SHAKE128 and SHAKE256, turning bytes into as many other bytes as one asks for.

Every path through the code is taken by a test or excluded for a reason, every function is proved, and every
requirement in `spec/requirements.txt` has a test that a judge found to test it. What is taken on trust is what the
unit `linux` declares of Linux's calls. The repository is kept by luci.rt, which measures all this before it accepts a
change. `docs/reference.md` lists the requirements and `docs/rules.md` the rules.

The unit `mldsa` gives signatures that hold against quantum computers, ML-DSA-87 of FIPS 204.
The unit `rs256` makes the signature with which a program logs in at GitHub as an App, and nothing that has to be believed for longer than minutes should rest on it.
RSA falls to a large quantum computer, so this unit is for logins that live for minutes, and what has to be believed for longer is signed with `mldsa`.

## Build with it

A program that uses these units needs a compiler that knows imports named `linux.CALL`.
`compiler/linux-calls.patch` brings them to Rattle. It is made for commit `3237c1496` of
https://github.com/anthropics/rattle, and applies there without a message: run
`git apply PATH/compiler/linux-calls.patch` in a checkout, then build the compiler as Rattle's own guide says.

The link makes the few instructions of each call itself, so a program that imports nothing else needs no C library,
no C compiler and no image.

A program names the units' sources itself, in the order of `UNITS`, and gives each only what it uses. The commands
for one unit are `rattle mir --crate-type=lib` and the like, as Rattle's guide has them; `UNITS` has the order and
what each unit uses.

The patch has been built together with two more changes that only measuring needs: lists of all paths, and programs
that record which of them they take. On the released commit alone it has been applied, but not built.

`luci.rt` measures with those two changes. Nobody needs them to use the units.

Licensed under the Apache License 2.0, see LICENSE.
