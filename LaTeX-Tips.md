# Common Errors

- ```
  [WARNING] Could not convert image /.../tex2pdf.../book/pandoc/pdf/src/_images/node.svg: check that rsvg-convert is in path.
    rsvg-convert: createProcess: posix_spawnp: does not exist (No such file or directory)
  Error producing PDF.
  ! Package svg Error: File `node_svg-tex.pdf' is missing.
  ```
  Install `rsvg-convert` (e.g., [`brew install librsvg`](https://formulae.brew.sh/formula/librsvg) if you're using homebrew)