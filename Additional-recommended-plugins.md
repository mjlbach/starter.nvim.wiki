The following plugins are worth investigating to see if they meet your usecase:

* [vim-vinegar](https://github.com/tpope/vim-vinegar) or [vim-dirvish](https://github.com/justinmk/vim-dirvish)
  * Enhances or replaces netrw, the file manager
* [vim-repeat](https://github.com/tpope/vim-repeat)
  * used with tpope (and more)'s plugins to make the repeat operator ('.') work on more operations
* [vim-surround](https://github.com/tpope/vim-surround) or [vim-sandwhich](https://github.com/machakann/vim-sandwich)
  * allows changing the surround from one "option" to another { option } with text motions
* [vim-sleuth](https://github.com/tpope/vim-sleuth)
  * auto-detects the indent rules for your project, also respects settings from editorconfig
* [impatient.nvim](https://github.com/lewis6991/impatient.nvim)
  * Kickstart should be "fast", but if you really want to optimize startup time you can try impatient.nvim which caches lua bytecode
