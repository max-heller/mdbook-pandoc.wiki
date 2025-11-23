# Common Configuration

## Emojis/Symbols

To render emojis and other symbols, configure fallback fonts that support them. For example:

```toml
[output.pandoc.profile.pdf]
pdf-engine = "lualatex" 
  
[output.pandoc.profile.pdf.variables]
mainfont = "Noto Serif" 
sansfont = "Noto Sans" 
monofont = "Noto Sans Mono" 
mainfontfallback = [
  "NotoColorEmoji:mode=harf", 
] 
monofontfallback = [
  "NotoColorEmoji:mode=harf", 
] 
```

See the `mainfontfallback, sansfontfallback, monofontfallback` section of [the Pandoc manual](https://pandoc.org/MANUAL.html) for more details.

# Common Errors

- ```
  [WARNING] Could not convert image /.../tex2pdf.../book/pandoc/pdf/src/_images/node.svg: check that rsvg-convert is in path.
    rsvg-convert: createProcess: posix_spawnp: does not exist (No such file or directory)
  Error producing PDF.
  ! Package svg Error: File `node_svg-tex.pdf' is missing.
  ```
  Install `rsvg-convert` (e.g., [`brew install librsvg`](https://formulae.brew.sh/formula/librsvg) if you're using homebrew)

- ```Error producing PDF.
  Error producing PDF.
  ! LaTeX Error: Unicode character 中 (U+4E2D)
                 not set up for use with LaTeX.
  ```

  The default LaTeX renderer, `pdflatex`, cannot handle general unicode characters. You can use a different one such as LuaLaTex or XeLaTex to get better support, and you'll need to use fonts that support the necessary characters as well. For example:

  ```toml
   [output.pandoc.profile.pdf] 
   pdf-engine = "lualatex" 
  
   [output.pandoc.profile.pdf.variables] 
   mainfontfallback = [ 
     "NotoColorEmoji:mode=harf", 
     "NotoSansMath:", 
     "NotoSerifCJKSC:", 
   ] 
   monofontfallback = [ 
     "NotoColorEmoji:mode=harf", 
     "NotoSansMath:", 
     "NotoSansMonoCJKSC:", 
   ] 
  ```

  Note the font configuration to use Noto CJK SC (Simplified Chinese). See also [Emojis/Symbols](#emojissymbols) and [the section on fonts in Pandoc's manual](https://pandoc.org/MANUAL.html#fonts).