Plans for Version 1.10
======================

These are the features and bug-fixes that will be part of version 1.10 of php-mode.

* **(Completed)** [Fix bug when indenting code in a closure.](https://github.com/ejmr/php-mode/issues/42)
* **(Completed)** Make coding style customizable via `M-x customize`.
* **(Completed)** Add heredoc support from [Philippe Ivaldi’s fork](https://github.com/pivaldi/pi-php-mode) if I get his permission.
* Add a mode menu.
* Add syntax highlighting for `declare()` syntax like `ticks` and `encoding`.
* Show global variables on Imenu.
* **(Completed)** Address compiler warnings over the use of `flet` in the code.
* Add the mode to [the Marmalade repo](http://marmalade-repo.org/).
* **(Completed)** [Fix bug for aligning method calls.](https://github.com/ejmr/php-mode/issues/43)
* **(Completed)** Add missing constants acceptable to `htmlspecialchars()` to the list of core constants to highlight.
* **(Completed)** Highlight method calls using `php-function-call-face`.
* **(Completed)** Add constants for the cURL module.