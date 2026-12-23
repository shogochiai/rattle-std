# rattle-std

What programs in [Rattle](https://github.com/anthropics/rattle) need of Linux and its library doesn't have: starting
other processes, waiting for them, ending them, and fencing them in.

Every path through the code is taken by a test or excluded for a reason, every function is proved, and every
requirement in `spec/requirements.txt` has a test that a judge found to test it. What is taken on trust is what the
unit `linux` declares of Linux's calls. The repository is kept by luci.rt, which measures all this before it accepts a
change. `docs/reference.md` lists the requirements and `docs/rules.md` the rules.

It needs a compiler with path dumps and with imports named `linux.CALL`, a fork of Rattle.

Licensed under the Apache License 2.0, see LICENSE.
