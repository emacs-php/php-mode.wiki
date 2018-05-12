# 💾 Installation

Since PHP Mode is not bundled with both Emacs built-in and [official ELPA](https://elpa.gnu.org/), you need to add [MELPA](https://melpa.org/) or [MELPA Stable](https://stable.melpa.org/) to your [.emacs Init file](https://www.gnu.org/software/emacs/manual/html_node/emacs/Init-File.html) (`~/.emacs.d/init.el`).

 * [Getting Started - MELPA](https://melpa.org/#/getting-started)
 * [Getting Started - MELPA Stable](https://stable.melpa.org/#/getting-started)

## Using `list-packages` menu

![](https://github.com/emacs-php/emacs-php.github.io/blob/master/gif/php-package-install.gif)

## Using `use-package`

If you are already using [use-package](https://github.com/jwiegley/use-package), installing PHP Mode is easy.

```el
(use-package php-mode :ensure t)
```
