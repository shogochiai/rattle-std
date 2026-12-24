# Rules of this repository

This repository has units in Rattle for programs in Rattle. luci.rt shows each architect and executor the rules by which
it measures every repository, which are in units/ldaemon/src/rules.md of its own one. Below them it shows these, which
only this one has:

- The library makes most of Linux's calls itself: see `std::os::linux`. Only the unit `linux` may declare the others, as
  `safe fn` in an `unsafe extern "C"` block, with `#[link_name = "linux.CALL"]`; it may also declare `poll`, since the
  library's contract for it asks for a proof by hand. Nobody proves such a declaration, so it has to be true of every
  call that its `requires` lets through, on any thread, and it says no more than that. Bytes that Linux only
  reads are a raw pointer or a `&`, since a bad address is an error and does no harm. What Linux writes is a `&mut`.
  In `units/` there is no other `unsafe`, but for a call of the library's own functions that take over or replace a descriptor. The tests have some more, such as `close` of a descriptor.
- A path that needs an error of Linux may be excluded if a test can't bring that error about. The reason says which.
- A test may start `/bin/sh`, what POSIX has beside it, and `setsid`. `a_setsid_child_goes_on`, `what_a_program_leaves_behind_is_ended` and `a_program_is_run_with_all_that_it_starts` in tests/t_process/src/main.rt start it. It waits for every process that it starts.
- A test never fails because the box is busy. What has to come is waited for up to 60 seconds, in small steps, and a
  limit that isn't the test's subject is 60 seconds. That something does NOT come is shown by an order of things and
  not by a short time: the program that should be dead waits for a file, the test makes that file once the program
  should be dead, waits 400 ms, and finds that nothing was written. A lower bound of a time is fine, an upper one is not.
- Every public function has a comment that says what it gives.
