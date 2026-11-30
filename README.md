# yank

![Rust](https://img.shields.io/badge/language-Rust-orange) ![Unlicense](https://img.shields.io/badge/license-Unlicense-green) [![Fe2O3](https://img.shields.io/badge/suite-Fe%E2%82%82O%E2%82%83-b7410e)](https://github.com/isene/fe2o3) [![Energy class A](https://raw.githubusercontent.com/isene/grade/HEAD/badges/A.svg "Energy class A")](https://github.com/isene/grade#grades-measured)

Clipboard history that pastes back where you were.

<img src="img/yank.svg" align="left" width="150" height="150">

Two halves in one binary. A recorder sits on X selection events
(CLIPBOARD and PRIMARY, so Ctrl+C and mouse selections both count)
and writes every copy to `~/.yank/hist/`: text, and copied pictures too.

It also keeps the two in step: a mouse selection becomes the CLIPBOARD
too, and a copy becomes PRIMARY, so `Shift+Insert` pastes the last
thing taken in every app.

A picker lists them newest first; Enter puts the one you chose into the
window you came from. No tray icon, no daemon that polls, nothing
running between copies.

<br clear="left"/>

## Usage

```sh
yank --watch           # the recorder, once per session (autostart it)
yank                   # the picker
yank --paste-into XID  # focus XID and paste (run by yank-pop)
```

The picker has two tabs. The left one is the history. The right one, `kept`,
has the entries you want for good: press `a` on a history entry to copy it
there, and it stays until you delete it (`~/.yank/keep/`). `Tab`, `←` `→` or
`h` `l` switch tabs.

The newest entry is on top in white, and each older one is a shade
greyer. The picked entry is bold, with an arrow in front. A `! command`
is gold, as in [deck](https://github.com/isene/deck), a link is blue, and
a path has its `LS_COLORS` colour (from `~/.local/share/lscolors.sh`
when yank starts without `LS_COLORS`).

In the picker: `↑ ↓` or `j k` select, `PgUp` `PgDown` jump a page,
`Enter` pastes, `d` deletes the entry, `q` quits.

`/` asks for a text and shows only the entries that have it, in any
case, in both tabs. `/` again starts from the filter, so you can add to
it; `Ctrl+U` clears it. `Esc` shows them all again.

`e` opens a text entry in your editor: `$EDITOR`, or
[scribe](https://github.com/isene/scribe) when that is not set. Save and
quit, and you are back in the list with the arrow on the changed entry, so
`Enter` pastes it. An entry you empty stays as it was.

While an entry is open in the editor, nothing is recorded. An editor
like scribe copies every piece it deletes, and none of those should land
in the history.

Text copied again moves to the top. It is not stored twice.

## Pictures

A copied picture is kept as a PNG: a screenshot, "copy image" in a
browser, a selection in an image editor. Its row says `picture`, its
size and its age, and the picture is shown beside the list while the
arrow is on it.

`Enter` puts it back on the clipboard and pastes it with `Ctrl+V`, the
key a browser, an image editor and Claude Code take a picture on.

- A copy that has both text and a picture, such as a browser's "copy
  image" with the address, is kept as two entries.
- The history keeps 20 pictures. Press `a` on one you want for good.
- A picture over 16 MB is not kept.
- The same picture copied again moves to the top. It is not stored twice.

The intended way in: a key that opens the picker in a terminal and
remembers the window that had focus. With tile:

```
exec /home/you/bin/yank --watch
bind Mod4+v exec /home/you/bin/yank-pop
```

where `yank-pop` is the two-line script in this repo's `bin/`.

## How the paste works

Enter makes yank own both CLIPBOARD and PRIMARY with the entry, then a
detached helper refocuses the target window (an EWMH
`_NET_ACTIVE_WINDOW` message, which tile honours) and sends one
Shift+Insert through XTEST.

Terminals paste PRIMARY on that key, most other X apps CLIPBOARD; owning
both makes the same keystroke work in either. The helper runs after the
picker's own terminal has closed, so the keystroke never lands in the
picker.

A picture goes to CLIPBOARD alone, since a terminal pastes PRIMARY as
text, and the key sent is `Ctrl+V`.

## Passwords stay out

A password manager marks what it copies as a password
(`x-kde-passwordManagerHint`). yank keeps no such copy, in the list or
on disk. [vault](https://github.com/isene/vault) sets the mark, and so
do KeePassXC and Bitwarden.

## Why not copyq

copyq worked until it did not: its selection-sync helpers hang under a
terminal that owns selections itself, pile up by the dozen, and its
process swarm filled the X server's XFixes subscription table so no
other clipboard tool could subscribe. yank is one process at idle,
woken only by XFixes when a selection changes.

## Battery

The recorder blocks in `wait_for_event`. A copy costs one event, two
requests (what the copy has, then the text or the picture) and one file
write. A mouse selection costs one request, as it is always text.
Idle: zero.

## Requirements

Linux, X11 with XFixes, `xclip` (to hold the selections after the
picker exits) and `xdotool` (for the paste keystroke). A picture is
shown in real pixels where the terminal shows images (glass, kitty),
and in coloured blocks elsewhere.

## Install

```sh
cargo build --release
ln -s "$PWD/target/release/yank" ~/bin/yank
cp bin/yank-pop ~/bin/
```

## Energy

The energy badge at the top works like the label on a fridge.
[grade](https://github.com/isene/grade#grades-measured) measured yank while nobody used the laptop. It used under 0.1 mW, which is class A.
The classes run from A, under 1 mW, to G, over 300 mW.

## License

Public domain (Unlicense).
