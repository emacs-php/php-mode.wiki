# 🐘 PHP

PHP Mode supports PHP 5.x to 8.x and a new syntax of PHP.  We will be able to edit PHP 5 until future syntax incompatibilities are introduced in the PHP version.

Note that when used in conjunction with [Flymake](https://www.emacswiki.org/emacs/FlyMake) or [Flycheck](http://www.flycheck.org/en/latest/), if the PHP versions of the development and production environments are different, the syntax introduced in the new version will not be detected as an error.  For example, if your application code works with PHP 5.6, there is a return type declaration.

If you can choose a version, look at [PHP Supported Versions](https://www.php.net/supported-versions.php) and choose the latest possible version.  All PHP 5.x versions and PHP 7.x are already deprecated.  **The newest PHP is the best PHP.**

# 📝 Emacs

It is recommended to use the latest stable version of [GNU Emacs](https://www.gnu.org/software/emacs/).

## versions

| Version | Support                               |
|---------|---------------------------------------|
|    29.1 | **Recommended**                       |
|    28.2 | **Recommended**                       |
|    28.1 | **Supported**                         |
|    27.x | **Not Recommended.** highlighting flickers |
|    26.3 | **Supported**                         |
|    26.2 | Compatible, but it is not tested.     |
|    26.1 | **Supported**                         |
|  ≦ 25.3 | **No longer supported**               |

* [**v1.24.3** Last version supporting Emacs 25.3 and earlier](https://github.com/emacs-php/php-mode/releases/tag/v1.24.3)
* [**v1.23.0** Last version supporting Emacs 25.1 and earlier](https://github.com/ejmr/php-mode/releases/tag/v1.23.0)
* [**v1.19.1** Last version supporting Emacs 24.2 and earlier](https://github.com/ejmr/php-mode/releases/tag/v1.19.1)

## for UNIX/Linux users

If you have compiled Emacs from source code, you should use the latest stable version.

If you are using an active supported operating system, it will probably work with the Emacs provided by its package repository.  If you can choose more than one Emacs version, please choose a new one.

We are planning a matrix of test releases and support periods based on [Debian's LTS support schedule](https://wiki.debian.org/LTS).  If you would like us to add the same version as the package of your distribution you would like to test, feel free to submit your request in [this issue](https://github.com/ejmr/php-mode/issues/464).

## for macOS users

Install Emacs from [Homebrew](https://brew.sh/) or compile from source code.  Alternatively you can download the installer from [GNU Emacs For Mac OS X](https://emacsformacosx.com/).

Do not use the Emacs bundled with macOS.  Do not try to use `/usr/bin/emacs` (Emacs 22) as it has security problems as and is too old.

## for Windows users

This package has not been fully tested on Windows, so if you find a problem with it, please report it.