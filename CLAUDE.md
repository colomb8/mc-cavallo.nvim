# mc-cavallo.nvim

## Goals and requirements
- A small, intuitive layer on top of Neovim's native multicursors: familiar keymaps (`<C-n>`, `<C-s>`, ...), follow mode on by default, clean exit.
- Requires Neovim >= 0.13, on both nightly and stable.

## Choices
- `common.setMCursor` uses `vim.api.nvim_mcursor` when it exists, otherwise an extmark in the `nvim.multicursor` namespace.
  - In 0.13.0-dev nightlies (e.g. `v0.13.0-dev-1644`) a bare extmark is not a live cursor: it only shows after `Q` and does not follow movement. So `nvim_mcursor` is required there.
  - 0.13 stable has no `nvim_mcursor` (`<C-n>` failed with "attempt to call field 'nvim_mcursor'"); its docs say an extmark in that namespace adds a cursor.
- Counting and clearing cursors go through the `nvim.multicursor` namespace on every version.

## TODO / open points
- Test the extmark branch by hand on 0.13 stable (the user has not tried stable yet).
