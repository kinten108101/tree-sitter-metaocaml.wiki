This repo contains tree-sitter grammar + Neovim queries for MetaOCaml. Currently this is implemented as a replacement / superset of the OCaml grammar, it is a soft fork of the upstream OCaml tree-sitter grammar.

---

(TO BE REMOVED) Compiling tree-sitter grammar for old versions of Neovim

Old Neovim uses old tree-sitter ABI versions (e.g. 13 or 14 instead of 15)

0. In Neovim, run `:checkhealth nvim-treesitter` to know which tree-sitter version `$TREESITTER` your editor is using.
1. In `package.json`, change the version of `tree-sitter-cli` to match `$TREESITTER`. Run `npm install` to synchronize this modification.
2. In `CMakeLists.txt`, change `TREE_SITTER_ABI_VERSION` to an appropriate integer version that should work with `$TREESITTER` (I'm not sure of the formula). Run `npm run generate` to synchronize this modification.
3. In Neovim, exit current session then start then `:TSInstall ocaml`. Apparently without restart you may catch some buggy behavior.