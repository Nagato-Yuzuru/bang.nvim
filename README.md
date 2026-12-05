# bang.nvim

[![CI](https://img.shields.io/github/actions/workflow/status/Nagato-Yuzuru/bang.nvim/ci.yml?branch=main&label=CI&style=flat-square&labelColor=282a36)](https://github.com/Nagato-Yuzuru/bang.nvim/actions/workflows/ci.yml)
[![Neovim](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FNagato-Yuzuru%2Fbang.nvim%2Fbadges%2Fneovim.json&logo=neovim&logoColor=white&style=flat-square&labelColor=282a36)](https://github.com/Nagato-Yuzuru/bang.nvim/actions/workflows/ci.yml?query=event%3Aschedule)
[![MIT](https://img.shields.io/github/license/Nagato-Yuzuru/bang.nvim?style=flat-square&labelColor=282a36&color=ff79c6)](LICENSE)

Pipe a selection, motion, or text object through a shell command.

Vim's `!` filters whole lines. bang.nvim filters exactly the text a motion, a
text object or a Visual selection covers, charwise, linewise or blockwise, and
puts the command's output in its place.

A command that fails leaves the buffer
alone. Everywhere else it behaves as the built-in filter does, and
[`:help bang-differences`](doc/bang.txt) lists the exceptions.

## Install

Neovim 0.11 or newer, on a Unix-like system. The Neovim badge shows the
result of the last daily CI run on the oldest supported release, the latest
stable release and nightly. Windows support is in progress
([#20](https://github.com/Nagato-Yuzuru/bang.nvim/issues/20)): command quoting
now follows `'shellquote'` and `'shellxquote'`, but Windows CI and the
Unix-dependent differential oracle are not set up yet.

With lazy.nvim:

```lua
{
  "Nagato-Yuzuru/bang.nvim"
   -- event = "VeryLazy",
}
```

With the package manager built into Neovim 0.12 (`:help vim.pack`):

```lua
vim.pack.add({ "https://github.com/Nagato-Yuzuru/bang.nvim" })
```

`g!`, `g!!` and `:Bang` are there once the plugin loads; no `setup()` call is
needed. Options live in `vim.g.bang`, and `:help bang-config` lists them.
`:checkhealth bang` says why the plugin does, or does not, work here.

## What it does

**A motion filters exactly the text it covers.** On the password of a Secret,
`g!iW`, then `base64`: the value is encoded in place, and the key beside it
stays. `g!iW` with `base64 -d` brings it back.

![g!iW on a YAML value, then base64: the value is encoded in place, the key stays; base64 -d brings it back](demo/motion.gif)

**A Visual block filters one column.** In a list of names and numbers, `<C-v>`
down the numbers, then `g!` with `sort`. The numbers reorder; the names beside
them never move.

![A blockwise selection over a column of numbers, then sort: the column reorders, the names stay](demo/block.gif)

**`.` repeats the last run.** Same motion, same command, no prompt.

![g!ip sorts one paragraph, then . sorts the next](demo/repeat.gif)

**A failing command leaves the buffer alone.** A mistyped command shows the
shell's error. Not a byte changes. To write the output anyway, as `!` does, set
`on_error = "replace"` in `vim.g.bang`, or use `:Bang!` for one run.

![g!ip with a mistyped command: the error shows, the paragraph is unchanged](demo/failure.gif)

Every way in:

- `g!{motion}` opens a `!` prompt for a shell command and filters the text the
  motion covers, charwise or linewise as the motion is.
- `g!!` filters the current line, and `[count]g!!` filters `[count]` lines.
- `{Visual}g!` filters the selection, charwise, linewise or blockwise as it was made.
- `.` repeats the last `g!`. A `:Bang` in between does not change what it repeats.
- `:[range]Bang {cmd}` filters the lines of the range. Typed from a charwise or
  blockwise Visual selection, `:'<,'>Bang` filters the selection itself.
- `:[range]Bang! {cmd}` writes the output even when the command fails, which is
  what `diff` and `grep` need.
- `:Bang` with no command offers the past commands from the `:` history and runs
  the one you pick.

## Documentation

The full manual is [`:help bang.nvim`](doc/bang.txt).

## Edge cases

[Edge cases](demo/edge-cases.md).

## License

MIT
