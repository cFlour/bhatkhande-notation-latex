# bhatkhande.sty

A LaTeX package for typesetting Hindustani classical music notation (Bhatkhande system) in Devanagari script, using a plain-Roman-letter shorthand.

Type notes using ordinary Roman letters (e.g. `S R g G M P d D N`), and the package converts them into properly formatted Devanagari notation: komal underlines, tivra marks, octave dots, lyrics, taal markers, and more.

## Requirements

- **XeLaTeX or LuaLaTeX**. Plain `pdflatex` will NOT work, since this package needs `fontspec` for Devanagari script support.
- A Devanagari font installed (default: **Noto Sans Devanagari**, free from Google Fonts).
- The LaTeX packages `fontspec`, `xstring` and `environ` (all loaded automatically).

## Setup

### On Overleaf

Set the compiler to **XeLaTeX** (Menu, then Compiler, then XeLaTeX). Upload `bhatkhande.sty` to the project root, next to your `.tex` file. If the font isn't found, upload the `.ttf` into a `fonts` folder in your project and change the font line in `bhatkhande.sty` to:

```latex
\newfontfamily\devanagarifont[Script=Devanagari,Path=./fonts/]{NotoSansDevanagari-Regular.ttf}
```

### On your own computer

1. **Download the font**: [Noto Sans Devanagari](https://fonts.google.com/noto/specimen/Noto+Sans+Devanagari) ("Download family" gives you `.ttf` files).
2. **Install it:**
   - **Windows**: double-click the `.ttf`, then "Install."
   - **Mac**: double-click the `.ttf`, then "Install Font" in Font Book.
   - **Linux**: copy the `.ttf` files into `~/.fonts/`, then run `fc-cache -f -v`.
3. **Check the name**: `fc-list | grep -i devanagari` (Mac/Linux) shows the exact installed name. Update the `\newfontfamily` line in `bhatkhande.sty` if it differs.
4. **Compile** with `xelatex yourfile.tex` (or `lualatex`), not `pdflatex`.

### Using the package

Put `bhatkhande.sty` in the same folder as your `.tex` file:

```latex
\documentclass{article}
\usepackage{bhatkhande}
\begin{document}
...
\end{document}
```

Notation blocks start a new paragraph, so you may want `\setlength{\parindent}{0pt}` in your preamble to avoid indented lines of plain notes.

## Syntax reference

### Note tokens

Every note follows this pattern (everything except the base letter is optional):

```
[.] LETTER [.] ['] [:lyric] [!marker]
```

| Position | Symbol | Meaning | Example |
|---|---|---|---|
| Before the letter | `.` | Lower octave (mandra saptak), dot below | `.G` |
| The letter | `S R G M P D N` | Uppercase = shuddha (natural) | `S` |
| The letter | `r g d n` | Lowercase = komal (flat), underlined | `r` |
| After the letter | `.` | Upper octave (tara saptak), dot above | `G.` |
| After that | `'` | Tivra mark: a small vertical tick above the note (can be switched to an overline, see Settings). Works mechanically on any letter unless checking is on | `m'` |
| After that | `:text` | Lyric/syllable, printed below the note (all lyrics on a line sit at the same depth) | `S:sa` |
| After that | `!text` | Marker, printed above the note (all markers on a line sit at the same height) | `S!x` |
| Before the whole token | `*` | Kan swar: shown small and raised, glued with no space to the following note | `*G R` |

Komal applies only to `r g d n`. Lowercase `s`, `m`, `p` print as plain Sa, Ma, Pa (they have no komal form), so `m'` is tivra Ma with no underline.

Modifiers can be combined on one token, e.g. `.r:re!x` = komal Re, lower octave, lyric "re", marker "x".

### Commands and environments

**`\swara{...}`** converts a single note token. Usable inline in ordinary prose:
```latex
The komal version is \swara{g}, and tivra Ma is \swara{m'}.
```

**`aalaap` environment** is free-flowing notation with no taal grid. Write a space-separated string of tokens:
```latex
\begin{aalaap}
S R g G M P d D N .n *G R:re!x
\end{aalaap}
```

**`taalnotation` environment** is for taal-synced compositions. Takes a taal name, splits notes on `|` into khands, and places the correct marker above the first note of each khand:
```latex
\begin{taalnotation}{teentaal}
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
```

**`\definetaal{name}{khand-sizes}{markers}`** defines a taal. Call it in your `.tex` preamble, or add it to `bhatkhande.sty` to have it everywhere:
```latex
\definetaal{teentaal}{4,4,4,4}{X,2,0,3}
\definetaal{jhaptaal}{2,3,2,3}{X,2,0,3}
\definetaal{rupak}{3,2,2}{0,2,3}
```
- **khand-sizes**: matra count per khand, comma-separated. Currently stored but not checked against what you type.
- **markers**: one per khand, in order. `X` for sam, `0` for khali, numbers for the rest. The number of markers defines how many khands make one avartan.

### Writing several avartans

**One block.** Keep writing khands and put `||` (or just `|`) where one avartan ends and the next begins. The package counts khands: each time it completes the taal's khands it ends the avartan with `||`, starts a new line, and starts the markers again (so sam `X` shows on every avartan):

```latex
\begin{taalnotation}{teentaal}
S R G M | P D N S. | S. N D P | M G R S ||
S R G M | P D N S. | S. N D P | M G R S ||
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
```

A line break in your source does **not** separate avartans or khands, so you must type the bar. Without it, the last khand of one avartan and the first khand of the next are read as a single khand. Extra or empty bars are ignored. Make sure each avartan has the right number of khands, since the package does not check matras.

To keep several avartans on the same line instead (wrapping only when the line is full), put `\avartanlinesoff` in the preamble.

**Separate blocks.** You can also write one block per avartan. Add `[tight]` to remove the blank line between them:

```latex
\begin{taalnotation}[tight]{teentaal}
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
\begin{taalnotation}[tight]{teentaal}
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
```

If a line is too long for the page, it wraps onto the next line at the nearest gap between notes; nothing runs off the margin.

### Spacing between notes

Spacing in your source does not matter: one space, many spaces, or a line break all give the same result. Every note is followed by the same gap (`\notegap`), except a kan swar, which stays attached to the note after it. Change the gap with `\renewcommand{\notegap}{\hskip 0.8em plus 0.2em minus 0.1em\relax}`.

### Spacing around notation blocks

`aalaap` and `taalnotation` leave a blank line before and after, with extra line spacing inside, so markers and lyrics don't collide with other text. Use `\begin{taalnotation}[tight]{teentaal}` to remove the blank lines for one block, or `\taalspacefalse` in the preamble to remove them everywhere.

## Checking notes (off by default)

By default the package draws whatever you type, so `g'` (tivra Ga) just gets a tick. You can turn on checking in the preamble:

```latex
\usepackage{bhatkhande}
\swarcheckon       % invalid notes are printed without the invalid mark, and a warning goes in the log
\swarcheckstrict   % same, but each invalid note is reported as an error
\swarcheckoff      % back to the default
```

With checking on, these are flagged and corrected:
- Tivra on anything except Ma (`g'`, `S'`): printed without the tick
- Komal Sa, Ma or Pa (lowercase `s`, `m`, `p` with no `'`): printed as the plain note
- A letter that is not a swara: printed as a bold `?`

Because the checks use the command's scope, you can also switch them on for one passage with a group, e.g. `{\swarcheckon ...}`. If you need to show an invalid note on purpose (for example when writing about it), leave checking off.

## Settings

Put these in your preamble after `\usepackage{bhatkhande}`:

```latex
\renewcommand{\tivrastyle}{bar}          % overline instead of the default vertical tick
\tivraclearanceoff                        % don't reserve extra space above tivra notes (default: on)
\renewcommand{\tivraclearance}{0.6ex}    % how much space is reserved above tivra (default 0.4ex)
\renewcommand{\notegap}{\hskip 0.8em plus 0.2em minus 0.1em\relax}  % gap after each note
\renewcommand{\markeroffset}{2ex}      % height of markers above the notes (default 1.7ex)
\avartanlinesoff                         % don't start each avartan on a new line
\renewcommand{\taallinefactor}{2.5}      % line spacing inside notation blocks (default 2)
\taalspacefalse                           % no extra blank line around notation blocks
\renewcommand{\octavedowngap}{0.3ex}     % fine-tune octave dot placement (also \octaveupgap)
```

## Current limitations

- `|` and `||` inside `aalaap` print as plain bars and have no khand logic (that only applies inside `taalnotation`).
- Khand sizes in `\definetaal` are stored but not checked against the notes you type.
- No true column alignment in `taalnotation`: khands are flowing text separated by bars, not a grid.
- Lyrics typed in Devanagari are not set in the Devanagari font yet.
- Not implemented yet, but planned:
  - **Meend**: curved line connecting two (possibly non-adjacent) notes
  - **Grouped notes in one matra**, e.g. `(G M P)`, with a curved underline
  - **Nested grouping**, e.g. `(G (M P) D)`

## Version history

Current version: **v0.5**

**v0.5**
- Markers above notes and lyrics below notes now sit at fixed levels, so they line up across a line (before, a tivra note pushed its marker higher and tall lyrics like "dha" hung lower). They only move out of the way if a note really needs the room, e.g. tivra plus an upper octave dot.
- Every note now gets the same built-in gap (`\notegap`), whatever spacing you type. This fixes the first two notes of a khand being joined together.
- In a multi-avartan block, each avartan now starts on a new line (turn off with `\avartanlinesoff`).
- Notation blocks wrap long lines onto the next line instead of running past the margin.
- Fixed the README and test example for several avartans: avartans must be separated by `||` or `|`, since a line break in the source separates nothing.

**v0.4**
- Optional note checking: `\swarcheckon`, `\swarcheckstrict`, `\swarcheckoff`. Off by default.
- Option to turn off the extra space above tivra notes: `\tivraclearanceoff`. On by default.
- Several avartans in one block now work: markers repeat on every avartan (before, only the first avartan got markers), and `||` is printed at the end of each avartan and at the end of the block.
- Stray or empty bars are ignored.
- An undefined taal name now gives a clear error message.

**v0.3.2**
- Komal now applies only to `r g d n`. Before, lowercase `m` (and `s`, `p`) were underlined too, so `m'` showed both an underline and a tick.
- The lower octave dot is placed using its own height, so it no longer overlaps the komal underline.

**v0.3.1**
- Added extra free space above tivra notes (`\tivraclearance`) so the mark does not touch text on the line above.

**v0.3**
- Tivra is now drawn as a small vertical tick above the note (the usual Bhatkhande form), with the overline kept as an option (`\tivrastyle`).
- Octave dots are centred above and below the note, where before the upper dot sat beside it.
- Lyrics and markers no longer move the note off the baseline, so notes on one line stay level.
- Added extra blank space and wider line spacing around `aalaap` and `taalnotation` blocks, with `[tight]` and `\taalspacefalse` to remove it, and `\taallinefactor` to adjust it.

**v0.2.1** (compile fixes found by testing on Overleaf)
- Fixed commands that do not exist in `xstring` (`\IfInStr` is `\IfSubStr`, `\StrAfter` is `\StrBehind`).
- Replaced `\overline`, which only works in math mode, with a hand-drawn mark.
- The note parser now stores each intermediate step in a named macro, which `xstring` handles reliably.
- Fixed the komal test (it never recognised lowercase), the empty-marker test, and the khand splitter, which would never have stopped.
- Empty tokens from extra spaces or line breaks are skipped instead of printing `?`.
- Devanagari font now loaded with `Script=Devanagari`.

**v0.2**
- Added lyrics (`S:sa`) and markers (`S!x`) on notes.
- Added kan swar (`*G R`).
- Added custom taals with `\definetaal`, and `taalnotation` now takes a taal name and puts the khand markers above the first note of each khand.

**v0.1**
- First version: `\swara` for single notes, with shuddha/komal by letter case, tivra with `'`, and octave dots with a leading or trailing `.`.
- Basic `aalaap` and `taalnotation` environments (no taal grid or markers yet).
