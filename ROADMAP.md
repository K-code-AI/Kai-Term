# Kai-Term Roadmap

Status vocabulary:

- **done** — implemented and verified.
- **in progress** — implemented, but runtime verification is incomplete.
- **pending** — not implemented.
- **blocked** — requires a dependency or interface decision.

## M0 — Research and architecture

Status: **done**.

- New project directory; old Kai-Term project deliberately not reused.
- Architecture document.
- Dependency report with verified Qt and plugin status.
- Initial CMake project.
- Development plan and handoff document.
- Version smoke test.

## M1 — Basic terminal

Status: **done; runtime verified offscreen and at a live Wayland session, on-screen
appearance not formally inspected**.

Implemented:

- Native terminal emulator; no `libvterm`.
- Application window and Qt terminal widget.
- PTY creation with `forkpty()`.
- Shell execution with configurable shell.
- Keyboard input and terminal output, with the byte encoding isolated in
  `src/terminal/keyencode.hpp` and checked both as pure bytes and through a real
  PTY.
- Basic resizing through `TIOCSWINSZ`.
- Scrollback buffer and a scrollback view: mouse wheel, Shift+PageUp,
  Shift+PageDown, Shift+Home, Shift+End, and an indicator along the right edge that
  shows how much history there is and where the window sits in it.
- Reflow. Retained lines are stored logically and re-wrapped when the width
  changes; the cursor keeps its window row and the line under it survives.
- Shell lifecycle. The session is signalled rather than the process group, so
  background jobs an exited shell left behind go with it; a job that traps HUP and
  TERM is killed after a short grace period; exit code and signal are reported; a
  shell named explicitly and found unusable says so instead of falling back.
- DECCKM application cursor keys for vim, less and fish Vi mode.
- Native VT parser for colors, cursor movement, erasing, and Unicode.
- Escape-sequence coverage beyond the basics: OSC 0/1/2 titles with the `ESC[22 t`
  and `ESC[23 t` stack, OSC 7 working directory, OSC 52 clipboard set and query,
  OSC 10/11 and OSC 4/104 colours, XTWINOPS size and title queries, the kitty
  keyboard query answered, SGR sub-parameters in both spellings, `?1005` UTF-8 mouse
  coordinates, `?2026` synchronized output paced to one repaint per 100 ms inside a
  block, the whole SGR attribute table including overline drawn as its own line, and
  DECSCUSR
  (`ESC[<n> q`) cursor shapes — block, underline, vertical bar — all three drawn and
  asserted offscreen by comparing the picture of the cell the cursor stands on.
- Headless parser, PTY, tmux ground-truth, input, PTY-input, scrollback, scroll
  indicator, process lifecycle and offscreen widget tests.

Not yet verified:

- How the rendered terminal looks to a person on a live X11 session. There is no X
  server, and no `Xvfb`, on the machine this is developed on, and the Wayland
  compositor here is not reachable from a shell session, so the X11 code path is
  reasoned about and not run. What was checked rather than assumed: the Qt plugins
  installed here are `linuxfb`, `minimal`, `offscreen`, `vkkhrdisplay`, `vnc`,
  `wayland` and `xcb`; the only server binary is `Xwayland`, which needs a compositor
  to run under and there is none installed (`weston`, `cage`), no `DISPLAY` or
  `WAYLAND_DISPLAY` in a shell session, no `/dev/fb0` for `linuxfb`, and no
  passwordless `sudo` to install any of it. The `vnc` plugin does start — the app
  comes up with `QVncServer created on port 5911` and a listening socket — so a real
  raster platform runs the widget here, but it is not the X11 path and its
  framebuffer would not yield to a hand-written RFB 3.3 client.
- Full shell compatibility across interactive applications.

Known limits, deliberately left:

- Cells hold a resolved colour, not a palette index, so an OSC 4 or OSC 10 change
  affects what is drawn afterwards and not what is already on screen.
- OSC 8 hyperlinks are consumed, not stored: the text renders and cannot be
  followed.
- Cursor blink is not animated: DECSCUSR's blinking variants select their steady shape, and SGR 5 and 6 set a flag nothing reads yet.
- `?2026` is repaint pacing, not an off-screen frame: inside a synchronized block the
  widget paints at most once every 100 ms, which is what removes the half-drawn
  frames, but a repaint still shows whatever had arrived at that moment rather than a
  complete frame assembled somewhere else.

## M2 — Terminal reliability

Status: **done; selection, clipboard, paste and mouse reporting verified headlessly,
offscreen, and against a live session; interactive applications other than btop have
not been driven with the mouse**.

Implemented:

- Mouse text selection: drag, double-click for a word, triple-click for a line,
  Shift+click to move the end of a selection, and selecting retained lines while
  scrolled up. Shift takes the mouse back from an application that grabbed it. The
  highlight follows its text as output arrives or the view scrolls, and is dropped
  once it leaves the window.
- Copy on demand with Ctrl+Shift+C, paste with Ctrl+Shift+V or middle click.
  A finished drag copies nothing anywhere. Newlines in
  a paste become carriage returns, and the payload is fenced with `ESC[200~` /
  `ESC[201~` when the application asked for bracketed paste.
- Mouse reporting: click, drag and any-event tracking, wheel reports, modifier
  bits, and classic, urxvt, SGR and hexadecimal SGR coordinates, isolated in
  `src/terminal/mouseencode.hpp` as a pure function.
- Screen, row and selection text extraction as pure functions
  (`src/terminal/text.hpp`), including double-width glyphs and rows shorter than
  the screen.
- The mode bits those features read (`?1000`, `?1002`, `?1003`, `?1006`, `?1015`,
  `?1016`, `?2004`) are tracked and cleared on reset.
- SGR and hexadecimal SGR reports written the way xterm reads them:
  `CSI < button ; column ; row M`. They were previously written with the
  coordinates first and without the leading `<`, which made every report
  unreadable to the application — btop ignored all clicks, wheel turns and
  selections because of it.
- New tests: `kai-term-mouse` (exact report bytes), `kai-term-selection` (selection
  geometry and text), a mouse phase in `kai-term-input-pty` (reports replayed
  through a real PTY), mode-state checks in `kai-term-scrollback`, selection, paste
  and reporting checks in `kai-term-widget-smoke`, where the reports are read back
  from the terminal's own tty with `cat`, and `kai-term-mouse-app`, which runs btop
  inside the widget and checks that its own scroll counter moves.
- New since the milestone closed: `kai-term-scrollbar` (the indicator's geometry and
  the view bounds it reads) and `kai-term-process` (exit status, signals, jobs left
  behind by an exited shell, an unusable shell). `ctest` runs all twelve.

Confirmed at a live Wayland session (2026-11-17): the selection reads as a
selection, selected text pastes into other applications, and general appearance is
acceptable. That session is also where the btop bug turned up.

Not yet verified:

- Clipboard and PRIMARY behaviour on X11 specifically; what was confirmed was
  Wayland.

Needed:

- X11 runtime verification, which needs a machine with an X server on it.

## M3 — Native session infrastructure

Status: **complete, headless**. Built, tested with no display, and not yet looked at by
a person: what a window showing a session looks like is still unverified.

A session is a pty and a screen model owned by a process of their own, so a window is a
view of a session rather than the thing keeping it alive.

- Session daemon: `kai-term serve`, in the foreground for whoever is watching it
  in a terminal. `kai-term` is the only program built — the daemon is the same binary
  started a different way, which matters because a separate daemon binary is a second
  thing to install, version and get wrong. One daemon per user, listening on
  `$XDG_RUNTIME_DIR/kai-term/daemon-v3.sock` — the number is the protocol it speaks, so a
  daemon left running by an older build is not the one a new build talks to (directory
  0700, socket 0600, and the peer's uid checked on every connection). Every missing level of that path is created, because
  pointing `$XDG_RUNTIME_DIR` somewhere of your own is how sessions end up somewhere
  specific.
- Unix socket IPC: `src/ipc/protocol.hpp`, a framed codec with escaped fields — length,
  kind, body — and `src/ipc/socket.hpp` for binding, connecting, stale-socket removal
  and peer credentials. No JSON, no external dependency; the payload is a handful of
  `key=value` pairs and records separated by `0x1e`.
- PTY ownership by the daemon: the daemon's reader thread per session feeds its own
  `Screen`, answers the queries programs ask (device attributes, cursor position), turns
  an OSC 52 copy request into a frame for a view to carry, and reaps the shell. A program
  that gets no answer waits — fish spends ten seconds on the device attributes query
  before announcing that its terminal is broken.
- Session create/list/attach/detach: `kai-term new|list|attach|detach|kill|send`, and
  `attach --window` for a window. The first `new` starts the daemon. (These read in the
  old long form until 2026-11-19; the verbs are where the M4 surface put them.) Attaching
  later is shown what is on the screen now, from a snapshot of the daemon's model rather
  than a replay of raw bytes, because replaying bytes at a different column count lays
  them out wrong.
- A snapshot carries the grid and the modes, and not the other screen buffer: attach to a
  session while `btop` holds the alternate screen, quit `btop`, and the view lands on what
  was on its primary screen when it joined rather than on the session's. The fix is a
  second painted buffer in the snapshot — paint the primary, enter the alternate, paint
  that — and it has to decide what to do about the primary screen's scrollback at the same
  time, which is the part that costs something.
- Kaida also reported a re-attached session "frozen until a key is pressed". A program
  that prints on its own keeps printing into a newly attached view in the checks, so the
  freeze is not general, and the two reports that *were* reproducible — no mouse, the
  frame of a full-screen program sitting inside the previous screen — are both now carried
  by the snapshot. Re-asked of a person: whether btop still looks frozen in a window that
  re-attached it, with this in. Nobody has looked yet, so it stays open.
- Process lifecycle: a view hanging up disturbs nothing; `detach` sends the views away
  and leaves the shell; `kill` and the shell exiting end it; `shutdown` stops the daemon
  and every session with it, leaving no socket behind. A descriptor is never closed under
  a thread blocked reading it, and waking one takes `SHUT_RDWR` — `SHUT_WR` only tells
  the program on the far end.
- Backend abstraction: `src/terminal/backend.hpp` is what the widget talks to — a
  descriptor, bytes in, bytes out, a size — with `PtyBackend` for a shell started here
  and `SessionBackend` for a session across the socket. Two differences are part of the
  interface rather than hidden in it: a pty has a child to notice leaving, and a pty is
  the terminal a program is asking questions of, so a view of a remote session answers
  nothing.
- Pane-scoped selection, the requirement carried into this milestone: the widget can be
  told where its panes are, a drag belongs to the pane its first press landed in, and the
  middle rows of a drag, the highlight and a three-click line all stop at that pane's
  edge. No panes means one pane, the screen; a press on a divider selects unclipped
  rather than not at all. Still deliberately not attempted for applications that draw
  their own splits inside one screen (tmux), which the terminal cannot know about without
  a protocol. Agreed with Kaida on 2026-11-17.
- New tests: `kai-term-ipc` (framing and field escaping), `kai-term-sockets` (paths,
  binding, stale sockets, peer credentials, directories that have to be created),
  `kai-term-snapshot` (a screen snapshot fed back into a fresh model reproduces it cell
  for cell), `kai-term-session` (126 checks over a real pty and a real socket),
  `kai-term-widget-session` (a window showing a session: what was already printed,
  typing, size, closing the window, a second window, being pointed at another shell),
  `kai-term-widget-panes` (real mouse drags across a pane boundary).

Not yet verified:

- What an attached window looks like is partly known now: Kaida attached to a live
  session, and the re-attach black screen and the missing scrollback found there are
  fixed and re-checked at a live attach. What a session feels like to use from another
  terminal, to someone who did not build it, is still for a person to say.
- X11, as before: no X server on this machine.

Needed:

- A person other than the one who built it to run `kai-term session new`,
  `kai-term open NAME` and `session attach` and say whether it reads well. (Kaida has run
  them at a live session, and the bugs those runs found — the black first screen, the
  missing scrollback — are fixed.)
- Scrollback now comes across on attach, including the primary screen and history
  behind an alternate-screen program. Only the last 2000 history rows are sent.
- One view's size is the session's size, last writer wins. Two windows of different
  heights attached to one session will fight, which a multiplexer has to decide about
  rather than leave to whichever resized last.
- Writes to views are blocking and serialised, so a client that stops reading can stall
  a session's output. A person's window is unlikely to do that; a script that attaches
  and stops reading can.
- The daemon cannot answer an OSC 52 *read* (a program asking for the clipboard): the
  daemon has no clipboard, and only a view does. A view answers a copy request from its
  own clipboard but not a read query.

## M4 — Native multiplexer

Status: **in progress**. The keep-this-shell keybind, the close question and the
in-terminal dialogs have been used live on niri, by Kaida, and the dialog's shape came
out of that use. The session list, the switch question and the margin rule are tested and
photographed offscreen and have not been seen on a live display yet.

Done:

- Every window's shell runs under the session daemon, which is started for the window if
  nothing is running. Nothing has to be launched before the terminal works; a window that
  cannot reach a daemon says so once and runs a shell of its own.
- **Ctrl+Shift+S** keeps the shell and starts a fresh one in the same window. The window
  stays, because what ended was the shell.
- **Ctrl+Shift+A** lists the sessions you could go back to, inside the terminal and in
  its own font, with what is happening in each; arrows or the number keys walk it and
  Enter goes there. Leaving a shell with something running in it asks the same question
  the close button asks first — Yes, No, or Save Session — because the switch ends
  that shell.
- Closing a window with something running asks — Yes, No, or Save Session, in that
  order, inside the terminal — and names every program out front, from the process
  group each place owns, so one question covers the whole window: a build in the third
  place is asked about, not only a program in the first (2026-12-06; before that the
  question named only the first place's program, and a session busy in its second pane
  read "at a prompt" to the window about to close it). Nothing is asked about a shell
  at a prompt. A kept session with
  something running is asked about like any other; what being kept changes is whether
  Save Session is offered, not whether the window asks. Kaida found the old rule by
  closing two of those without being asked, which is the sort of thing a rule should
  not survive.
- How often that happens is a setting, `confirm_quit = never|running|always`, under the
  same three words Old-Term's `confirm_quit` takes. It lives in the config file
  (built 2026-11-19, below), and `KAI_CONFIRM_QUIT` overrides it there.
- Kept and unkept sessions are different things, and losing a window by accident does not
  destroy an unkept one. See ARCHITECTURE.md.
- A window can be pointed at another shell while it stays open, which is what restoring
  means; pane clipping from M3 is in place and waiting for a host that draws splits.

### The command surface, agreed with Kaida on 2026-11-17 — built 2026-11-19

The `session` word goes away, sessions get numbers, and the words come straight after
`kai-term`. Agreed verb by verb rather than in one sweep, because the long form
(`kai-term session attach -s work`) is what made the whole thing feel like work.
Retired words are not silent: typing `kai-term session list` says the sentence has a
shorter form now. What is not here yet is the attached view's status line, below.

```
kai-term                      a new window, as before
kai-term list                 kept sessions, and any shell a window lost; marks the one
                              you are standing in
kai-term new [NAME]           create a session, print its id, leave you where you were
kai-term attach [ID]          show a session in this terminal, with a status line on top
kai-term attach -n NAME       the same, by name — names may be sentences, quoted
kai-term attach ID --window   a Kai-Term window onto it instead
kai-term detach               leave the session you are in; takes no argument
kai-term send ID TEXT [--enter]
kai-term save [ID] [NAME]     keep a session, optionally naming it; no id = this one
kai-term kill ID              end a session that was kept
kai-term start | shutdown | serve      automatic now; kept for debugging and labelled so
```

Keys reserved while this is being built, so that a later feature does not quietly take
one that has become somebody else's: **Ctrl+Shift+F** file manager, **Ctrl+Shift+N**
new tab, **Ctrl+Shift+H** switch between side-by-side panes and a tab view. The last two
have had their keys since 2026-11-23: they ask the session, which owns the panes, and the
answer comes back on the tab bar to every window looking at it. **H** changes the mode and
every window learns it, and now every window draws the change: in side-by-side mode a window
shows its places at once rather than one at a time.

The rules behind it:

- **A number is the handle.** The daemon assigns it, `list` shows it first, and it is what
  `attach` takes without a flag. `-n` / `--name` is how a name is used instead; there is
  no guessing from the shape of a word, and no `-s`.
- Numbers are not reused while anything is running. When the last session goes, counting
  starts again at 0. Nothing is written to disk, so ids belong to the daemon's life.
- The session a command is run from is known to itself (`KAI_SESSION` in its environment),
  which is what lets `detach` and `save` be argument-free and lets `list` mark where
  you are.
- **Attaching shows a status line above the session's screen** — which session, what is
  running in it, how to leave — because attaching into a session from inside one is
  otherwise invisible, and people lose afternoons in nested terminals that way.
- A shell a window is holding, unkept, is nobody's session: it is not listed and cannot be
  attached to. Once its window is gone it is a session in every sense — listed,
  attachable — because at that point it is the only copy of the work there is.
- `new` takes its shell and directory from the environment. Config file, when there is
  one, is where a difference from the system default belongs; not a flag on every verb.
- Gone: `session <verb>`, `open NAME`, `-s`, `--as`, `--shell`, `--cwd`, `--rows`,
  `--cols`, `--text`. Nothing is kept "for compatibility" — nothing is released, and a
  word that means two things is what we are undoing.

One thing that was asked for cannot be had: **a terminal cannot tell Ctrl+Shift+S from
Ctrl+S.** A letter with Ctrl produces one byte and Shift is not in it — which is also why
Ctrl+Shift+D could never be the leave key in an attached view, since what arrives there is
Ctrl+D, the shell's own end-of-file. So the letter is the same on both sides and the
Shift is only where it can be seen: the window uses Ctrl+Shift+S, because Qt really does
receive the two separately, and the attached view says `Ctrl+S to leave`, which is the
byte that actually arrives. Ctrl+Shift+D is retired rather than kept as an alias, and
plain Ctrl+S still reaches the shell from the window, where it means stop and start.

Needed:

- Horizontal and vertical splits, pane selection and resizing, and multiple windows and
  tabs — see *Replacing tmux* below, which is the order they go in and why.
- The attached view's **persistent** status line — which session, what is running in it.
  The escape is built: Ctrl+S leaves the view and keeps the shell, and a notice on entry
  says so. A status line that survives a full-screen program is the harder thing and is
  deliberately not faked: a raw byte pipe cannot hold a row against an app that places
  its cursor by absolute address, so a real line wants the view to emulate the screen —
  keep a model and repaint it a row down — rather than relay bytes. That is its own
  piece of work, not a coat of paint on the relay.

### Replacing tmux — agreed with Kaida on 2026-11-21

The goal said out loud, because it changes what several of these features are *for*: kai-term
is the thing you keep open, and neither `tmux` nor another terminal emulator is needed
alongside it. That is a different target than "have features like tmux". tmux is useful
because a session carries the work — including where the work is *arranged* — so the test
here is not how many commands exist but whether the layout survives the thing showing it.

**The daemon owns the layout.** Decided 2026-11-21, over the alternative that was days
faster. Splits, tabs, sizes and which pane is focused belong to the session; a window is a
view of it, and so is an attached terminal. The cost is paid before anything is visible: the
wire grows layout messages and the daemon grows a record of something it does not draw. What
it buys is the whole point — attach from a tty, from a second window, or after the window
that made the layout was closed, and the arrangement is the arrangement. The window-local
version would have worked quickly and would have left an attached terminal permanently unable
to show your splits, with a state migration behind it whenever that stopped being true.

The order, and the reason each step is where it is:

1. **Layout in the session record** — windows, each a tree of panes with sizes, plus the
   protocol to read and change it. Nothing on screen yet. Everything below is a client of
   this, which is why it cannot come after them.
2. **Panes in the window** — `setPanes()` with the cells each pane owns, focus, resize, one
   divider drag at a time, and **one shell per pane**: the record has always said how many
   panes there are, and the daemon still runs one shell regardless, so this is where a split
   starts meaning a second program rather than a second copy of one. M3 built the pane-scoped selection and clipping in 2026-11 and
   said out loud that it was waiting for a host that draws splits; this is that host.

   Built on 2026-11-23, in this order because each needed the one before it: the shells follow
   the arrangement (`reconcileShells`), so a pane added starts the same program in the same
   directory at the size of the cell it owns — `stty size` inside the left half of an
   80-column split answers 39, not 80 — and a pane removed takes its program with it while the
   shells that still have a tab carry on, because **a shell belongs to a place in the tab bar,
   not to a node of the tree**. A view looks at one place at a time and is routed both ways: a
   pane's output goes only to the views looking at it, and its typing goes to the program it
   can see. `ShowPane {pane}` switches a view, refused out loud when the number is past the end
   of the bar. The bar travels on the wire (`Tabs {panes, focused}`, with the welcome and
   whenever it changes) because it is the session's bar: a pane added from a second window, or
   from `set-layout` in a terminal, appears in the first one. A window draws it — numbered tabs,
   the one it is looking at lit, **Ctrl+Shift+Left** and **Right** to step along them, a press
   on a tab to jump — and the grid gives up a row to make room, with the click mapping moved to
   match so a press still lands on the character under the pointer.

   A window now draws two places at once (2026-11-23): in side-by-side mode it opens a second
   connection to the other place, keeps a screen and a reader for it, and paints both into the
   cells the bar named, on a hairline divider. Clicking a half moves the typing to it — a place
   you can see but cannot type into would be a picture of a split, not a split — and one block
   cursor marks the half being typed into. The connection opens at the window's whole size,
   never its cell, so a second view does not shrink the session; the neighbour reads on its own
   thread and minds the same "quiet, not gone" rule the window's own reader does. A window onto
   a session does this on its own; one handed a connection shows exactly the place it was given.

   Still here: the dividers from `dividerRects()`, and a drag of one divider at a time going to
   `resizeDivider`. What came after the two places (2026-11-24, with the scroll work alongside):
   more than two places in one window — every place the bar names is painted, three and four at
   a time — a cursor and a selection of its own in the place being looked at while the
   neighbours show their own text untouched, and history in a neighbour's half: a place left
   behind keeps its scroll, so the neighbour paints what was walked away from rather than a
   blank half or the live bottom.
3. **Tabs and windows** — **Ctrl+Shift+N** a new tab, **Ctrl+Shift+H** between side-by-side
   and a tab view, both reserved since 2026-11-17 so nothing else could take them. Both keys
   are wired (2026-11-23): `NewPane`, `ClosePane` and `SetViewMode` on the wire, refused out
   loud when asked for something that is not there — the last place in a session, or a mode
   that is neither of the two. A new place too is refused out loud when the window is too
    narrow to share it — but only side by side: in the tabs view every place fills the
    window, so a new place is never refused for want of size (Kaida, 2026-12-06: "we should
    not be limited by size when spawning tabs in tab view"), and the room is asked about on
    the way back instead — switching from tabs to side by side is refused with a word about
    the window when a place would have nothing to draw in. A refusal no longer closes the
    window that caused it and is said along the bottom of it instead; a place shown on its own fills the window, and the
   one a window is looking at is marked in the accent. The drawing that follows **Ctrl+Shift+H**
   — the panes' contents side by side, a screen and a connection per pane in the window — is
   built (2026-11-23, step 2 above): pressing H now changes the picture.
4. **The attached view emulates the screen instead of relaying bytes.** The status line above
   already needs it; so do panes in a tty, and the prefix key below. kai-term is in an odd
   position here — `screen.hpp` and the parser are Qt-free, which is how the tests run
   headless at all — so what is missing is a raw-mode input loop, a repaint that writes a
   diff rather than a screen, and keys encoded back out. It is weeks, and it is the biggest
   single unlock on this list.
5. **A prefix key in the attached view, chords in the window.** The split is forced, not
   stylistic: a tty cannot tell Ctrl+Shift+S from Ctrl+S (above), so a chord that works in a
   window cannot cross that boundary. The window keeps the chords it has; the attached view
   gets a prefix, which is also the one piece of tmux muscle memory worth importing on
   purpose.
6. **The odds and ends people miss on the first day**, each small: copy-mode, per-pane
   titles, zooming one pane to fill the view, a layout file, `pipe-pane`-style logging.
   `kai-term send ID TEXT` is already `send-keys`.

**Step 1 is built, 2026-11-23.** `src/session/layout.hpp` is the record: a tree of splits per
tab, each branch naming which way it divides and what share lies to the left of or above the
divider, and a session holding its tabs and which one is showing. It writes itself as words
and reads those words back, which is what makes one shape serve as a preset file, as the
answer to `kai-term layout`, and as a wire message, instead of three. The two questions this
section left open were answered by building it: the shape is a tree of splits, because a
divider being dragged is a share moving between two areas and a fixed grid cannot say that.

**A tab IS a pane** (Kaida, 2026-11-23, settling it the same day with photographs of both
states). A session holds one tree of panes, each pane holding a shell of its own, and the
record also says how they are being shown: `view side-by-side` draws the tree, `view tabs`
gives the pane being looked at the whole window with a bar along it, one tab per pane,
switched the way a browser switches pages. The same shells either way, so switching views
moves nothing and nobody arranges the same work twice. The level this section first assumed
— tabs each holding their own tree of panes, which is tmux's windows — was built, tested,
and taken out the same day: a session with four panes has four tabs and four shells, and
nothing wants one tab to be split while the others are not.

The daemon holds one per session and answers for it — `command=layout` reads it,
`command=set-layout` replaces it, and both are on the command line as `kai-term layout ID`
and `kai-term set-layout ID < FILE`. A whole arrangement is read before any of it is applied,
so a file with a typo in it is refused and names the line, and the session keeps what it had.
What follows it now: the daemon runs a program per pane, a view is routed to the one it is
looking at, a window draws a tab bar for the session's places, and — since 2026-11-23 — a
window draws several panes' contents at once. What is left of step 2 is the dividers between
them, which is what `dividerRects()` is for.

The size of a session went with it: **the smallest view wins**, retiring the rule the daemon
had from the beginning, that the last view to speak decides. Two windows on one session used
to reflow it every time the other was touched, and a session stayed small for every window
after the small one that closed. Nothing looking is not a reason to resize, so a session with
no views keeps the size it had.

- **A config file, built 2026-11-19** (`src/config/config.hpp`, tested headless in
  `tests/config.cpp` and wired in `tests/app_window.cpp`). key=value, comments allowed,
  unknown keys announced with their line rather than skipped, environment beats file —
  and split into two files the same day Kaida asked for it: `~/.config/kai-term/kai-term.conf`
  for behaviour (`confirm_quit`, and now the window's body: `font_size`, `cols`, `rows`,
  `background_opacity`, `foreground_opacity`, all followed by the real window) and
  `~/.config/kai-term/theme.conf` for
  colours (the six window colours and the sixteen ANSI palette entries, `color0`
  through `color15`). The theme file is read last, so the file the picker writes wins
  where the two overlap. A line's `=` is optional, added 2026-11-21 so a theme written
  for kitty is read as it stands — and the names are kitty's too (`selection_background`,
  `color0`), so a theme written here can be read back over there, while the screen keeps
  saying `selection` and `black`.
- **Real transparency, built 2026-11-19.** Two settings because two decisions:
  `background_opacity` is how much of the desktop shows through the ground, and
  `foreground_opacity` is how solid the text, cursor, selection and dialogs are — text you
  cannot read is worse than a desktop you cannot see. Per-pixel alpha on a translucent
  surface, not `setWindowOpacity`, which is an X11 `_NET_WM_WINDOW_OPACITY` request: it does
  nothing on a Wayland compositor (the bug Kaida hit — "no matter the setting it's fully
  opaque") and where it works it fades the glyphs along with the background. Both are
  editable in the picker as `1..100` (100 = solid) and are saved to the behaviour file,
  which is where the rest of them live.
- **The settings menu, built 2026-11-19** (Ctrl+Shift+K). Font size, the two
  transparencies, padding, scrollback, cursor style, `confirm_quit`, the cursor's blink
  (since 2026-11-21: `cursor_blink`, milliseconds per half-blink, `0` = no blinking, walked
  fifty a press because one millisecond a press is five thousand presses) and — since
  2026-11-21 —
  the theme, whose row steps between the themes on disk *and* opens the colour editor with
  Enter; the menu steps aside for it rather than closing, so what you had changed is still
  changed on the way back and the keys return to the same row. Walked in the
  window with the preview being the window, saved to `kai-term.conf`. Built so an
  invalid value cannot be reached — rows clamp to their ranges and a choice row only
  steps between the answers it has — and drivable with the mouse as well as the keys,
  which is also why percentages are shown `100`/`075`/`005`: a value that changes width
  moves the digits out from under the cursor. Three settings came with it
  (`scrollback`, `padding`, `cursor_style`), the scrollback one honoured in the daemon
  as well as the window because that is where the history a snapshot reads from lives.
  A `cursor_style` named in the file is locked against the session's own `DECSCUSR`, on the
  same authority the colours have, and the lock is held by the window rather than by the
  screen so that it outlives starting a session and moving onto one.
- **The colour editor, built 2026-11-21** (Enter on the settings menu's `theme` row). The
  twenty-two colours of a theme, in the order they are noticed — the window's own six, then
  each palette colour beside its bright version — with the name they will be written to under
  them, Enter opening that field and capitals arriving intact. It shows every colour the
  window has room for at a size worth reading and scrolls only when it must, marking the
  direction of what is off-screen with a triangle in the air the panel already left. It took
  over from Ctrl+Shift+P, and the `e` that used to open the name field: a panel where Enter
  opens the thing the keys are standing on needs one rule, not two.
- **The colour mixer, built 2026-11-20** (Enter on a colour row). Six bars — red, green,
  blue, hue, saturation, lightness — the caption across the strip painted in the colour being mixed,
  and the six hex digits for when you already know. Left and right change the value on
  every row, the hex row included; `Shift+Left`/`Shift+Right` move the digit cursor.
  The sentence sits on the window's own background at its own opacity, and the word at the
  end of the strip — a stop in the walking ring, so the arrows reach it too — alternates
  that with black and white. `src/config/colormixer.hpp` is
  Qt-free and keeps the wheel in tenths so the bars and the wheel stay one colour
  (`rgb → hsl → rgb` is exact for every colour); the app-window test drives a bar with the
  pointer and reads the mixed colour off the disk afterwards.
- **The command line says what it can do, built 2026-11-20.** One help text, drawn from a
  table of the commands, printed one argument per row; `kai-term <command> --help` and
  `kai-term help <command>` give that command's own page. A dash-word the program does not
  know prints the page and exits 2 instead of opening a window — which is what a typo'd
  `--config-dir` used to do, quietly wearing the default settings. `-c FILE` /
  `--config FILE` names the settings file to run against and takes the colours from the
  `theme.conf` beside it (a directory is accepted, since that is what path completion
  hands back), and both forms are stripped from `argv` before Qt sees it, wherever they
  sit. `setConfigDir` and `setConfigFile` each give the whole answer: neither leaves half
  of the other's answer standing.
- **Light what the keys are on, built 2026-11-20.** The highlight used to fill the row; now
  it goes behind the value in the colour list and the settings menu, and behind the colour
  band in the mixer — painted behind the ramp, so lighting a band never paints over one of
  its colours — and the mixer is titled with the colour it is editing. Rows take two pixels
  of air between them, in pixels rather than cells so the air survives a small panel, and
  `panelFont` accounts for them. A row that *is* the answer — a line in the question
  overlay, a session in the list — keeps its whole-line band, because there "this line" is
  the true thing to say. `OverlayHit::highlight` records the one lit rect, which is what the
  checks ask rather than a guess at where a band was drawn.
- **A panel is as large as what it holds, built 2026-11-20.** The line of keys along the
  bottom of every panel was set in the same size as the rows and drawn on one unbreakable
  line, so it was the widest thing in every panel and the panels were measured from it: a
  menu about a font size came out as wide as a sentence about arrow keys. It is small print
  now (`kPanelHintScale`) broken over as many lines as the panel's width needs, the panel is
  as wide as its table, and the two words and the hint are laid out by one function so a
  hint that turns out to need two lines cannot be painted through the words. A panel's type
  also starts below the terminal's (`kPanelFontScale`) — the window did not get smaller, the
  menu is a menu — its corners are cut (`panelRadius`, from four pixels to a corner you can
  see), and its title and its last row each have air of their own (`kTitleGapRows`,
  `kPanelBottomAir`, both in rows so they are the same shape of gap at every size).
  (Kaida, 2026-11-20: "The settings windows are too large and should be more rounded
  ( the tooltips are the culprit, they take too much space and make the windows larger,
  tooltips should have a reduced size)"; then, on the first cut, "It could be a little bit
  bigger, it feels cramped now", which is why the type is at nine-tenths and not
  eight-tenths.) The colour picker's `(e to edit)` note went the same way: written beside the
  theme name, in a value column ten cells wide, a note twelve cells long walked out through
  the panel's side — it is said along the bottom with the panel's other keys now, and the
  height is reserved for whichever of the two lines the panel is saying, so walking to the
  name changes the words and not the size of the panel under them. Fifteen checks, each seen
  to fail with its feature off, including one that reads the gutter outside the panel's right
  edge and asks whether anything at all was painted there.
- **Themes are files, built 2026-11-20.** `theme` in `kai-term.conf` says which colours to
  wear: left out or `Default.conf` for `theme.conf`, which is what has always held them and
  what the picker writes, a bare name for a file in `~/.config/kai-term/themes/`, and
  anything with a slash for the path it is. One theme file is read per launch, so a named
  theme replaces the default rather than layering over it, and it is still read last.
  `resolveThemePath`/`listThemes` answer it in the Qt-free reader; `applyConfigColours` came
  out of `adoptConfig` so the settings menu can wear a theme before writing anything, and
  leaving puts it back. The settings menu ends in that choice row, and the picker gained a
  `theme` line — the name without its `.conf`, because every theme has one — which is shut
  until `e` opens it, takes a caret the arrows walk, and is confirmed by Enter. Saving under
  a name that already exists asks in the panel itself (title becomes the question, the two
  words become the two answers); a name that does not writes a new file with every colour,
  because a new file starts empty, and points `theme` at it.
  (Kaida, 2026-11-20: "We add a 'Theme = Default.conf' to our config and a sub-directory
  'themes' … the colour picker now becomes the theme creator with a field for the name".)
- **A menu fits the window it is in, built 2026-11-20.** A panel is measured in cells from
  its own content and knew nothing about the window's size, so a small window got a panel
  painted off both its edges, its hint under its rows and its two words on top of them.
  `panelFont()` gives a panel a smaller drawing font until it fits — the terminal's own
  font is never touched — and the buttons stopped sizing themselves from the window's font,
  which is what had them landing on the last row. `tests/tools/panelview.cpp` photographs
  all three panels at four window sizes, because this machine has no screen to look at.
- **A window holds its theme, a session does not, closed 2026-11-20.** An attached window
  used to apply its theme only to its chrome and leave the screen's ink and ground to
  whatever the snapshot re-sent, so every colour the theme file had not *named* came back
  from the session — and came back again on every resize. `applyTheme` now sets the
  defaults either way, and an attached view locks the whole theme rather than only the
  named lines. Kaida's rule: "anyway windows hold the theme, not sessions".
- **System defaults in `/etc/kai-term/`, deferred** — Kaida's call on 2026-11-19: the
  same two names under `/etc/kai-term/` as system defaults, read first and overridden
  by the user's files, "later, when we do a way to install it down the line". The path
  functions, the per-file parsing and the read order are already shaped for it, so it
  will be a call to `parseConfigFile` and not a rethink.
- **The theme picker: a TUI inside the terminal, with a live preview — built
  2026-11-19**, agreed with Kaida the same day. Ctrl+Shift+P opens it over the grid:
  twenty-one rows — the five window colours and the sixteen palette entries under plain
  names — walked with the arrows or hjkl, a hex digit replacing the one under the
  cursor, Enter saving, Esc leaving nothing written. The state machine is
  `src/config/themepicker.hpp`, Qt-free and tested headless; the widget paints what it
  says and the preview is the window itself, every keystroke going through the same
  `applyTheme` a file goes through. Saving rewrites only the lines that moved, in
  place, through a temp file and a rename — comments, alignment, and settings it has
  never heard of survive byte for byte. The palette rows ride the authority rule that
  already governs themes: a colour the config named is a lock above the session's
  `OSC 4/10/11`, the palette colours the entries the config left unnamed, and cells keep
  what they were written with.

- **A saved theme supersedes the session, and `--config-dir` overrides the config** —
  built 2026-11-19, at Kaida's report that the theme "goes back to default colour when
  starting fresh, when starting a new session, and even when attaching an old session."
  The config was read but washed out: fish and prompt tools write `OSC 10/11` at startup
  and a session's snapshot carries its own colours. Now a colour the config names is a
  lock in the `Screen` that outranks the session on every window including an attached
  one, while an unnamed colour stays the session's to recolour. `--config-dir DIR` reads
  both files from `DIR` — the one escape hatch for a different set of settings.

## M5 — File manager

Status: **pending**.

Needed:

- Single pane.
- Navigation, sorting, hidden files.
- Mouse support.
- Associated terminal.
- Basic file operations.

## M6 — Advanced file manager

Status: **pending**.

Needed:

- Dual panes.
- Copy/cut/paste and drag-and-drop.
- Image and text previews.
- File editing.
- Bookmarks and advanced navigation.

## M7 — Integration

Status: **pending**.

Needed:

- Integrate terminal, multiplexer, sessions, file manager, config, and keybindings.
- Test lifecycle combinations.

## M8 — Optimization and release

Status: **pending**.

Needed:

- Resource and error handling.
- Crash handling and logging.
- Configuration improvements.
- Documentation.
- Packaging and X11/Wayland verification.
