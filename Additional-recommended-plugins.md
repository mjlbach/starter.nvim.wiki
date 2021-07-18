The following plugins are worth investigating to see if they meet your usecase:

* telescope-fzf-native
  * This replaces the lua based filtering method of telescope with one written in C. This substantially improves Telescope's performance (and sorting quality)
* vim-vinegar or vim-dirvish
  * Enhances or replaces netrw, the file manager
* vim-repeat
  * used with tpope (and more)'s plugins to make the repeat operator ('.') work on more operations
* vim-surround or vim-sandwhich
  * allows changing the surround from one "option" to another { option } with text motions
* vim-sleuth
  * auto-detects the indent rules for your project
