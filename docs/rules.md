# Rules of this repository

This repository has units in Rattle for programs in Rattle. A change is accepted only if every path is taken by a test
or excluded for a reason, every function is proved, and every requirement has a test that a judge agrees with.

## Files

- `UNITS`: a unit on each line, `KIND NAME [DEPENDENCY...]`, below the units that it needs. `lib` and `bin` are in
  `units/NAME/`, and their paths and theorems count. `test` and `kit` are in `tests/NAME/`. A `kit` is a library that
  only tests use. The root module is `src/lib.rt` for a `lib` or `kit`, and `src/main.rt` for a `bin` or `test`.
- `spec/requirements.txt`: `[REQ_...]`, `title:`, `text:` and `tests: UNIT::FUNCTION, ...`. A line that starts with
  spaces goes on with the one above. Every test unit is named by a requirement, and every requirement has tests.
- `spec/exclusions.txt`: `exact PATH :: REASON` or `prefix PATH :: REASON`. Only for a path that no input takes, or that
  needs an error of Linux that a test can't bring about. The reason says which, and why.
  A path that is only hard to reach needs a test, and code that nothing needs is removed.
- `docs/reference.md` is computed. Never write it. Every requirement is cited there.

## Code

- Every file is in Rattle's Rust dialect: `#![targets("x86_64-linux")]` and `#![dialect(Rust)]` in the root module, and
  nothing else to prove by hand. There is no crate but Rattle's own library and the units above.
- The library makes most of Linux's calls itself: see `std::os::linux`. Only the unit `linux` may declare the others, as
  `safe fn` in an `unsafe extern "C"` block, with `#[link_name = "linux.CALL"]`; it may also declare `poll`, since the
  library's contract for it asks for a proof by hand. Nobody proves such a declaration, so it has to be true of every
  call that its `requires` lets through, on any thread, and it says no more than that. Bytes that Linux only
  reads are a raw pointer or a `&`, since a bad address is an error and does no harm. What Linux writes is a `&mut`.
  There is no other `unsafe`, but for a call of the library's own functions that take over or replace a descriptor.
- `a + b` has a path that panics if it overflows. Use `saturating_add` and the like, or `checked_add` where it matters.
- `v[i]` has a path that panics. Use `get`, or an iterator.
- A `const` of a number counts as a function that is never called. Use a `fn`.
- A value that is moved in only one arm gives paths that no input takes. Borrow, or clone, instead.
- Derived `PartialEq`, `Clone` and `Debug` have a path for each variant. Derive only what is used.
- A match's arm, an `if`, each `&&` and `||`, and a `?` are choices. A closure is a function of its own. A loop has a path
  from its start, and one from each round. Short functions have few paths; join two choices only if they are one thought.
- A table, as a `match` over many keys or a list that is searched, is better than a chain of choices.
- Comments say why, in plain sentences. Names are whole words. Every public function has a comment that says what it gives.

## Tests

- A test is a function with no arguments at the top level of a `test` unit, `fn NAME() {`, closed by a lone `}`, and
  called by `main`. It uses `assert!`. It may start `/bin/sh` and what POSIX has beside it, use threads, and write files
  below a folder that it makes in /tmp and removes again. The folder's name has the number of the test process,
  since two trees can be measured at once. It waits for every process that it starts.
  A bound test that `main` doesn't call shows nothing, and the gate says so.
- The judge sees a requirement's text, the bodies of its bound tests, and the functions of the test unit and its kits that
  these use, and nothing else. So the body shows the inputs and what is expected of them, and the text says no more than
  the tests show. A changed helper is judged again with every test that uses it, so helpers are short.
- A test or kit defines no macro, and imports nothing as `assert`, `assert_eq`, `assert_ne` or `panic`.
- A test never fails because the box is busy. What has to come is waited for up to 60 seconds, in small steps, and a limit
  that isn't the test's subject is 60 seconds. That something does NOT come is shown by an order of things and not by a
  short time: the program that should be dead waits for a file, the test makes that file once the program should be dead,
  waits 400 ms, and finds that nothing was written. A lower bound of a time is fine, an upper one is not.

## Measuring

`LUCI_TOOLS=/opt/luci/tool/4dbc5063f0b1 python3 /opt/luci/hand/native/step4.py --root FOLDER --missed` compiles,
proves and runs all units, and names the paths that no test takes. A path reads `function start [block:arm, ...] end`.
Measure with it.
