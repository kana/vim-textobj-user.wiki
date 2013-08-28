[vim-textobj-user](https://github.com/kana/vim-textobj-user) is a library plugin for [Vim](http://www.vim.org/) to define *your own [text objects](http://vimdoc.sourceforge.net/htmldoc/motion.html#text-objects)* without handling many edge cases and complex stuffs.

To avoid reinventing wheels, please add links to plugins to the following tables when you write your own text objects or find text objects written by somebody:


## Generic purpose text objects

| Plugin name                                                                            | Author                                            | Summary                                                                                                           |
| -------------------------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [vim-textobj-between](https://github.com/thinca/vim-textobj-between)                   | [thinca](https://github.com/thinca)               | `af{char}`/`if{char}` for a region between `{char}`s                                                              |
| [vim-textobj-comment](https://github.com/glts/vim-textobj-comment)                     | [glts](https://github.com/glts)                   | `ac`/`ic` for a comment                                                                                           |
| [vim-textobj-continuous-line](https://github.com/rhysd/vim-textobj-continuous-line)    | [rhysde](https://github.com/rhysde)               | `av`/`iv` for lines continued by `\` in C++, sh, and others                                                       |
| [vim-textobj-datetime](https://github.com/kana/vim-textobj-datetime)                   | [kana](https://github.com/kana)                   | `ada`/`ida` and others for date and time such as `2013-03-13`, `19:51:45`, `2013-03-13T19:51:50`, and more        |
| [vim-textobj-diff](https://github.com/kana/vim-textobj-diff)                           | [kana](https://github.com/kana)                   | `adh`/`idh` and others for various elements in diff(1) output                                                     |
| [vim-textobj-entire](https://github.com/kana/vim-textobj-entire)                       | [kana](https://github.com/kana)                   | `ae`/`ie` for the entire region of the current buffer                                                             |
| [vim-textobj-fold](https://github.com/kana/vim-textobj-fold)                           | [kana](https://github.com/kana)                   | `az`/`iz` for a block of folded lines                                                                             |
| [vim-textobj-function](https://github.com/kana/vim-textobj-function)                   | [kana](https://github.com/kana)                   | `af`/`if` for a function / extensible for any language                                                            |
| [vim-textobj-gitgutter](https://github.com/gilligan/textobj-gitgutter)                 | [gilligan](https://github.com/gilligan)           | `ih` for a changed hunk marked by [vim-gitgutter](https://github.com/airblade/vim-gitgutter)                      |
| [vim-textobj-indblock](https://github.com/glts/vim-textobj-indblock)                   | [glts](https://github.com/glts)                   | `ao`/`io` for a block of indentation (i.e. spaces)                                                                |
| [vim-textobj-indent](https://github.com/kana/vim-textobj-indent)                       | [kana](https://github.com/kana)                   | `ai`/`ii` for a block of similarly indented lines / `aI`/`iI` for a block of lines with the same indentation      |
| [vim-textobj-jabraces](https://github.com/kana/vim-textobj-jabraces)                   | [kana](https://github.com/kana)                   | `aj{X}`/`ij{X}` for a block surrounded by various Japanese braces such as `「foo」` and `【bar】`                 |
| [vim-textobj-lastpat](https://github.com/kana/vim-textobj-lastpat)                     | [kana](https://github.com/kana)                   | `a/`/`i/` for a region matched to the last search pattern                                                         |
| [vim-textobj-line](https://github.com/kana/vim-textobj-line)                           | [kana](https://github.com/kana)                   | `al`/`il` for the current line                                                                                    |
| [vim-textobj-parameter](https://github.com/sgur/vim-textobj-parameter)                 | [sgur](https://github.com/sgur)                   | `a,`/`i,` for an argument to a function                                                                           |
| [vim-textobj-space](https://github.com/saihoooooooo/vim-textobj-space)                 | [saihoooooooo](https://github.com/saihoooooooo)   | `aS`/`iS` for a region filled with various space characters                                                       |
| [vim-textobj-syntax](https://github.com/kana/vim-textobj-syntax)                       | [kana](https://github.com/kana)                   | `ay`/`iy` for a syntax-highlighted item                                                                           |
| [vim-textobj-underscore](https://github.com/lucapette/vim-textobj-underscore)          | [lucapette](https://github.com/lucapette)         | `a_`/`i_` for a region between `_`s such as `bar` in `foo_bar_baz`                                                |
| [vim-textobj-url](https://github.com/mattn/vim-textobj-url)                            | [mattn](https://github.com/mattn)                 | `au`/`iu` for a URL                                                                                               |
| [vim-textobj-variable-segment](https://github.com/Julian/vim-textobj-variable-segment) | [Julian](https://github.com/Julian)               | `av`/`iv` for a region between either `_`s *or* camelCaseVariables                                                |


## For specific languages

| Plugin name                                                                         | Author                                            | Summary                                                                                                              |
| ----------------------------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [vim-textobj-latex](https://github.com/rbonvall/vim-textobj-latex)                  | [rbonvall](https://github.com/rbonvall)           | For LaTeX: `a$`/`i$` for an `$equation$`, and more                                                                   |
| [vim-textobj-php](https://github.com/akiyan/vim-textobj-php)                        | [akiyan](https://github.com/akiyan)               | For PHP: `aP`/`iP` for a range between the PHP delimiters such as  `<?php` and `?>`                                  |
| [vim-textobj-python](https://github.com/bps/vim-textobj-python)                     | [bps](https://github.com/bps)                     | For Python: `af`/`if` for a function, `ac`/`ic` for a class                                                          |
| [vim-textobj-rubyblock](https://github.com/nelstrom/vim-textobj-rubyblock)          | [nelstrom](https://github.com/nelstrom)           | For Ruby: `ar`/`ir` for a block                                                                                      |
| [vim-textobj-sigil](https://github.com/vimtaku/vim-textobj-sigil)                   | [vimtaku](https://github.com/vimtaku)             | For Perl: `ig` for a variable such as `$foo` / `ag` for a more complex expression                                    |
