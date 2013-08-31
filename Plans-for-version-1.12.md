**Release Date:** 1st of September 2013

**Note:** This list represents what we *will try our best* to complete before the date above, so not everything listed is guaranteed to be part of the next version.

* **(Complete)** Show links to the project site and wiki when using `M-x customize-group`.
* **(Complete)** Treat `unset()` as a language built-in.
* **(Complete)** Correctly highlight `enddeclare`.
* **(Complete)** Do not treat `const` as a type-hint.
* Show constants via Imenu, including both those using `const` and `define()`.
* **(Complete)** Automatically enable PHP Mode for Amaka scripts.
* **(Complete)** [Fix indentation with magic constants.](https://github.com/ejmr/php-mode/issues/102)  There is [a related issue](https://github.com/ejmr/php-mode/issues/75) and [a relevant mailing list post](http://article.gmane.org/gmane.emacs.help/89444).
* **(Complete)** [Fix marching indentation with multiple catch blocks.](https://github.com/ejmr/php-mode/issues/68)
* **(Partially Fixed)** [Fix multi-line use statements.](https://github.com/ejmr/php-mode/issues/100)
* [Fix indentation for heredocs and nowdocs.](https://github.com/ejmr/php-mode/issues/113)
* Fix Imenu not recognizing static methods.
* **(Complete)** Mention in the README that the Marmalade repository has an out-dated version of PHP Mode.
* **(Complete)** Add installation instructions to the README.  (Wow we've never actually done this...  Big oversight on my part---ejmr)
* Thoroughly search for any conflicts between PHP Mode and [Web Mode](http://web-mode.org).
* **(Complete)** If Web Mode is available and `web-mode-extra-php-constants` exists then include those values in `php-constants`.
* [Fix <code>M-q</code> on comments beginning with the pound sign.](https://github.com/ejmr/php-mode/issues/76)
* **(Complete)** Fix PHP Mode not applying the correct syntax highlighting to function calls using sub-namespaces.
* **(Complete)** [Fix aligning chained method calls inside of arrays.](https://github.com/ejmr/php-mode/issues/115)