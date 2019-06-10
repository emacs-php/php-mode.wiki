# 💾 Installation

Since PHP Mode is not bundled with both Emacs built-in and [official ELPA](https://elpa.gnu.org/), you need to add [MELPA](https://melpa.org/) or [MELPA Stable](https://stable.melpa.org/) to your [.emacs Init file](https://www.gnu.org/software/emacs/manual/html_node/emacs/Init-File.html) (`~/.emacs.d/init.el`).

 * [Getting Started - MELPA](https://melpa.org/#/getting-started)
 * [Getting Started - MELPA Stable](https://stable.melpa.org/#/getting-started)

## Using `list-packages` menu

 1. Run <kbd>M-x list-packages</kbd> and choose `php-mode` package.
 2. Press <kbd>RET</kbd> and `Install` button, or <kbd>I</kbd> and <kbd>x</kbd> key in package list.

> ![](https://github.com/emacs-php/emacs-php.github.io/blob/master/gif/php-list-package.gif)

## Using `packages-install` command

> ![](https://github.com/emacs-php/emacs-php.github.io/blob/master/gif/php-package-install.gif)

## Using `use-package`

If you are already using [use-package](https://github.com/jwiegley/use-package), PHP Mode will be automatically installed simply by adding the `:ensure t` keyword.

```el
(use-package php-mode :ensure t)
```
