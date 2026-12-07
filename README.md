# bhatkhande.sty

A LaTeX package for typesetting Hindustani classical music notation (Bhatkhande system) in Devanagari script, using a plain-Roman-letter shorthand.

Type notes using ordinary Roman letters (e.g. `S R g G M P d D N`), and the package converts them into properly formatted Devanagari notation — with komal (flat) underlines, tivra (sharp) overlines, octave markers, lyrics, taal markers, and more.

## Requirements

- **XeLaTeX or LuaLaTeX** — plain `pdflatex` will NOT work, since this package needs `fontspec` for Devanagari script support.
- A Devanagari font installed (default: **Noto Sans Devanagari**, free from Google Fonts).
- The following LaTeX packages (all commonly available, loaded automatically by `bhatkhande.sty`):
  - `fontspec`
  - `xstring`
  - `environ`

## Setup

### On Overleaf

Many Google/Noto fonts are already available in Overleaf's TeX distribution. Just make sure the compiler is set to **XeLaTeX** (Menu → Compiler → XeLaTeX) and try compiling. If the font isn't found, upload the `.ttf` file (see below) directly into your Overleaf project and point `fontspec` at the local file instead of the font name.

### On your own computer

1. **Download the font**: [Noto Sans Devanagari](https://fonts.google.com/noto/specimen/Noto+Sans+Devanagari) — click "Download family," which gives you `.ttf` files.
2. **Install it:**
   - **Windows**: double-click the `.ttf` file → "Install."
   - **Mac**: double-click the `.ttf` file → it opens in Font Book → "Install Font."
   - **Linux**: copy the `.ttf` files into `~/.fonts/` (create the folder if needed), then run `fc-cache -f -v` in a terminal.
3. **Confirm the name**: run `fc-list | grep -i devanagari` (Mac/Linux) to see the exact installed font name, in case it doesn't match "Noto Sans Devanagari" exactly. Update the `\newfontfamily\devanagarifont{...}` line in `bhatkhande.sty` if needed.
4. **Compile** with `xelatex yourfile.tex` (or `lualatex yourfile.tex`), not `pdflatex`.

### Using the package in a document

Put `bhatkhande.sty` in the same folder as your `.tex` file, then:

```latex
\documentclass{article}
\usepackage{bhatkhande}
\begin{document}
...
\end{document}
```

## Syntax reference

### Note tokens

Every note follows this pattern (everything except the base letter is optional):

```
[.] LETTER [.] ['] [:lyric] [!marker]
```

| Position | Symbol | Meaning | Example |
|---|---|---|---|
| Before the letter | `.` | Lower octave (mandra saptak) | `.G` |
| The letter | `S R G M P D N` | Uppercase = shuddha (natural) | `S` |
| The letter | `r g d n` | Lowercase = komal (flat) — rendered underlined | `r` |
| After the letter | `.` | Upper octave (tara saptak) | `G.` |
| After that | `'` | Tivra mark — a small vertical tick above the note (can be switched to an overline, see Settings). Works mechanically on any letter; musical validity isn't checked | `m'` |
| After that | `:text` | Lyric/syllable, printed below the note | `S:sa` |
| After that | `!text` | Marker, printed above the note | `S!x` |
| Before the whole token | `*` | Kan swar — shown small and raised, glued with no space to the following note | `*G R` |

Multiple modifiers can be combined on one token, e.g. `.g':sa!x` = komal Ga, lower octave, tivra mark, lyric "sa", marker "x".

### Commands and environments

**`\swara{...}`** — converts a single note token. Usable inline in ordinary prose:
```latex
The komal version is \swara{g}, and tivra Ma is \swara{m'}.
```

**`aalaap` environment** — free-flowing notation with no taal grid. Write a space-separated string of tokens:
```latex
\begin{aalaap}
S R g G M P d D N .n *G R:re!x
\end{aalaap}
```

**`taalnotation` environment** — for taal-synced compositions. An optional `[tight]` argument removes the extra blank line before/after the block: `\begin{taalnotation}[tight]{teentaal}`. Takes a taal name as an argument, splits notes on `|` into khands, and automatically places the correct marker above the first note of each khand:
```latex
\begin{taalnotation}{teentaal}
S R G M | P D N S | S N D P | M G R S
\end{taalnotation}
```

**`\definetaal{name}{khand-sizes}{markers}`** — defines a taal. Can be called in your `.tex` document (before first use) or added directly to `bhatkhande.sty` if you want it available everywhere by default:
```latex
\definetaal{teentaal}{4,4,4,4}{X,2,0,3}
\definetaal{jhaptaal}{2,3,2,3}{X,2,0,3}
```
- **khand-sizes**: comma-separated matra count per khand. Currently stored but not enforced against what you actually type.
- **markers**: comma-separated, one per khand, same order — `X` for sam, `0`/`O` for khali, numbers for the rest.

## Settings

Put these in your preamble after `\usepackage{bhatkhande}`:

```latex
\renewcommand{\tivrastyle}{bar}        % overline instead of the default vertical tick
\renewcommand{\tivraclearance}{0.6ex}  % free space above the tivra mark (default 0.4ex)
\renewcommand{\taallinefactor}{2.5}    % line spacing inside notation blocks (default 2)
\taalspacefalse                         % no extra blank line around notation blocks
\renewcommand{\octavedowngap}{0.3ex}   % fine-tune octave dot placement (also \octaveupgap)
```

## Current limitations

- `|` and `||` inside `aalaap` print as plain literal bars — no khand logic there (that's only active inside `taalnotation`).
- No validity checking yet (e.g. `g'` won't warn that tivra Ga isn't a real note).
- No true column/grid alignment in `taalnotation` — khands are separated by a `|` in flowing text, not lined up in a table.
- The following are designed (syntax agreed) but not yet implemented:
  - **Meend** — curved line connecting two (possibly non-adjacent) notes
  - **Grouped notes in one matra** — e.g. `(G M P)` with a curved underline
  - **Nested grouping** — e.g. `(G (M P) D)`

## Version

v0.3 — swara conversion, octave/komal/tivra, lyrics, markers, kan swar, custom taal definitions, `aalaap` and `taalnotation` environments.
