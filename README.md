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
| After that | `:text` | Lyric/syllable, printed below the note | `S:sa` |
| After that | `!text` | Marker, printed above the note | `S!x` |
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

**One block.** Just keep writing khands. The package counts khands, and each time it completes the taal's khands it ends the avartan with `||` and starts the markers again from the beginning (so sam `X` shows on every avartan):

```latex
\begin{taalnotation}{teentaal}
S R G M | P D N S. | S. N D P | M G R S
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
```

The bars between khands are added for you. You may type `||` between avartans if you like; extra or empty bars are ignored. Make sure each avartan has the right number of khands, since the package does not check matras.

**Separate blocks.** If you want exactly one avartan per line, use one block per avartan. Add `[tight]` to remove the blank line between them:

```latex
\begin{taalnotation}[tight]{teentaal}
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
\begin{taalnotation}[tight]{teentaal}
S R G M | P D N S. | S. N D P | M G R S
\end{taalnotation}
```

A long single block wraps onto new lines on its own at a space between notes.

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

## Version

- v0.4: swara conversion, octave/komal/tivra, lyrics, markers, kan swar, custom taals with repeating avartans, optional note checking, `aalaap` and `taalnotation` environments.  
- v0.3: swara conversion, octave/komal/tivra, lyrics, markers, kan swar, custom taal definitions, `aalaap` and `taalnotation` environments.
