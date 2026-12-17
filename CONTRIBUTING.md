# Contributing to PlatinumSnd

Thank you for wanting to help. PlatinumSnd is a small project with one
maintainer, working in spare time. The rules below exist so that neither your
time nor the maintainer's is wasted.

**In short:**

1. **Discuss before you write code.** Open an issue and agree on the change
   first. Pull requests without prior discussion are likely to be rejected,
   however good they are.
2. **Contribute only what can ship under the MIT licence, and never the
   sounds.** Your own code is licensed under MIT; code from elsewhere must be
   under a licence compatible with it. The sound pack is Apple's and stays out
   of this repository.
3. **Keep the tests green.** Every test must pass, and the pull request must say
   what you ran and, for anything that touches Hammerspoon, on which version of
   macOS.

## The most useful contribution: reports from other Macs

What the Spoon hears depends on what each application tells the accessibility
API, and that varies between applications and versions of macOS. A report that a
control sounds right, wrong or not at all in a particular application is
valuable even without a fix. So is a run through any part of the
[verification checklist](docs/mac-verification.md). Open an issue with the
details listed below.

## Reporting a problem

Search the existing issues first, and keep to one problem per issue. Issues are
for bugs and agreed work.

If there is no sound at all, check the
[sound pack](README.md#the-sound-pack-is-not-in-this-repository) and the
[permissions](README.md#what-you-need) first: the Spoon is silent until you add
the pack. Some silences and double sounds are deliberate, and the README lists
them under
[What stays silent, deliberately](README.md#what-stays-silent-deliberately) and
[Known behaviour that is not a bug](README.md#known-behaviour-that-is-not-a-bug).

Please include:

- **What happened:** the application, the control you used, what you expected to
  hear, and what you heard instead.
- **The diagnostic report:** run `spoon.PlatinumSnd:diagnose()` in the
  Hammerspoon console and attach `platinumsnd-diagnostics.txt` from your
  Desktop. It records the versions of macOS, Hammerspoon and PlatinumSnd. To
  have it inspect a particular application, run
  `spoon.PlatinumSnd:diagnose({delay = 10})` and bring that application to the
  front before the ten seconds are up. Read the report before you post it: it
  can include your home folder's path, the name of your display, the
  application in front and the title of its window.
- **For a wrong or missing sound:** run `spoon.PlatinumSnd:dryRun(true)`, repeat
  the action, and paste the lines the console prints. They show which sound the
  Spoon chose. `spoon.PlatinumSnd:dryRun(false)` turns the sounds back on.

If the diagnostic report cannot be produced, give the three versions by hand.

## Proposing a change

Open an issue that describes the problem and the change you have in mind, and
wait until the approach is agreed before writing code. A pull request that
arrives without that discussion is likely to be rejected, however well made,
because:

- every change to the Hammerspoon side has to be checked by hand, and by ear, on
  a Mac;
- the design and the reasons behind it are recorded in the
  [design document](docs/2026-07-29-platinum-sounds-spoon-design.md), and a
  change that does not fit them costs more to review than to write;
- some things are deliberately left out, such as per-application suppression,
  per-family volume, muting during calls, and sounds with no honest modern
  trigger.

For a new or changed sound, name the event that should trigger it and the Apple
constant it corresponds to in [docs/sound-decode.md](docs/sound-decode.md). The
mapping follows what Apple's constants say each sound is for, not what it
happens to sound like.

For anything that asks the accessibility API more questions, say how many and
how often. Each one is a synchronous call into another process on Hammerspoon's
only thread, and several sounds stay silent because of that cost.

## Licensing

The code is free software under the [MIT licence](LICENSE). By contributing, you
agree that your contribution is licensed under it, as GitHub's terms of service
also provide ("inbound=outbound"). There is no contributor agreement to sign,
but you must have the right to submit what you send: it is your own work, or
your employer allows it, and it carries no third party's code except as
described here.

The Spoon contains no third-party code and needs nothing but Hammerspoon, so
propose any addition in the issue first. Code from elsewhere may be added only
under a licence compatible with MIT:

- **Accepted:** MIT, the BSD licences, ISC, zlib, and Apache 2.0. Keep the
  original licence and copyright notices with the code; modified Apache-licensed
  files must also say that they were changed.
- **Not accepted:** GPL, LGPL and AGPL code, which would bring their terms with
  it; licences that forbid commercial use; and code with no licence at all,
  which nobody may redistribute.

**Never commit:**

- the sounds, in any format, or anything made from them. `.gitignore` keeps
  everything in `snd/` out except its placeholder, so do not force a file past
  it;
- other Apple files, such as system software or development headers. Naming a
  constant and its value, as `docs/sound-decode.md` does, is fine;
- diagnostic reports or logs from your own Mac.

## AI-assisted contributions

AI-assisted contributions are welcome on the same terms as any other. Say in the
pull request which tool you used and for what. You must have read, understood
and tested every line you submit, be able to explain it, and answer review
comments yourself. The licensing rules above apply in full: you must have the
right to submit the result under MIT.

## Tests must be green

Before opening a pull request:

- **The test suites:** all must pass. They need Lua 5.4 but neither Hammerspoon
  nor a Mac:

  ```sh
  cd tests
  lua5.4 -e 'for _,s in ipairs{"test_resolver","test_soundmap","test_axpolicy",
    "test_rolemap","test_fgate","test_menugate"} do require(s) end;
    os.exit(require("runner").run())'
  ```

- **On a Mac:** the suites cover only the modules marked `PURE`. If you changed
  any other Lua file, also:
  - reload Hammerspoon and run `spoon.PlatinumSnd:diagnose({guided = true})`,
    which adds the steps that need you to open a menu or drag a file;
  - work through the items in the
    [verification checklist](docs/mac-verification.md) that cover what you
    changed, and listen to the result with the sound pack in place;
  - check that `spoon.PlatinumSnd:stop()` still leaves nothing running: every
    event tap, timer, watcher and observer you add must be torn down there.

  There is no continuous integration, so paste the suites' last line
  (`154 passed, 0 failed`, for example) into the pull request. If you ran the
  diagnostics, paste the report's summary too, and name the checklist items you
  went through and the versions of macOS and Hammerspoon. If you could not test
  on a Mac, say so.

- **New behaviour comes with a test,** and a bug fix with a test that fails
  before the fix and passes after it. Where the behaviour lives in a Hammerspoon
  call that the suites cannot reach, add or update an item in the verification
  checklist instead. A new test file also has to be added to the command above,
  here, in the [README](README.md#development) and in `tests/runner.lua`.

## Writing the change

- Decisions go in the pure modules: `axpolicy.lua`, `fgate.lua`, `menugate.lua`,
  `resolver.lua`, `rolemap.lua` and `soundmap.lua`. They never use `hs`, and
  take the time, geometry and file existence as parameters. The other files
  gather inputs from Hammerspoon and act on the answers.
- Sources never name sound files. They emit events such as `button.press`, and
  `soundmap.lua` alone says which sound each one plays.
- Each event is sounded by one source only, so that nothing is heard twice.
- Event tap callbacks return immediately and leave accessibility calls to a
  later tick. A slow callback delays the user's clicks, and macOS may disable
  the tap.
- Timings, distances and limits go in `obj.tuning` in `init.lua`, with a comment
  saying why, rather than inline.
- Match the surrounding code. Indent with two spaces and keep lines within 80
  columns. Comments say why, not what.
- Public methods in `init.lua` carry Hammerspoon docstrings. When you change
  one, regenerate `docs.json` from the repository's root, using Hammerspoon's
  `hs` command-line tool:

  ```sh
  hs -c "hs.doc.builder.genJSON(\"$(pwd)\")" | grep -v "^--" > docs.json
  ```

- When behaviour changes, update the [README](README.md) and the documents in
  `docs/` that describe it in the same pull request.

## Commits and pull requests

- One logical change per commit, and one topic per pull request. A clean-up goes
  in its own commit, saying that it changes no behaviour.
- Commit subjects are short sentences, starting with a capital and without a
  full stop or prefix, for example "Stop treating a window drag as a file drag".
  The body says what changed, why, and how it was checked. Plain text, no
  Markdown.
- Rebase onto `main` rather than merging it in.
- In the pull request, link the issue where the change was agreed, list what you
  tested and where, and say if an AI tool helped.

## Conduct

Be courteous and patient. The maintainer may lock or close a discussion that is
not.
