# xiupos.net

Posts live in `src/content/blog/` and can be written in:

- Markdown (with KaTeX math and TikZ diagrams)
  - `.md`
  - `.mdx`
  - `.ipynb` (converted to `.ipynb.md` automatically)
- Typst
  - `.typ`

## Building

Install [mise](https://mise.jdx.dev).
The submodules are also required.

```sh
git clone --recursive https://github.com/xiupos/xiupos.net
cd xiupos.net
mise install
mise node-install
mise dev    # http://localhost:4321
mise build  # outputs to dist/
```
