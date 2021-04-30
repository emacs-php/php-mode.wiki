> Notice: This feature is not actively maintained. See [Unmaintained Features](https://github.com/emacs-php/php-mode/wiki/Unmaintained-Features).

## `php-search-documentation` using local manual

When this feature is enabled, `php-search-documentation` (which is bound to `C-c C-f` by default) will open a locally installed manual in your browser instead of the online manual at [www.php.net](https://www.php.net/manual/).

### Setup

Download “Many HTML files” for your favorite language from [Download documentation](https://www.php.net/download-docs.php) and expand the file.

Put follows code into your .emacs (`~/.emacs.d/init.el`) file:

```el
(custom-set-variables
 '(php-manual-path (expand-file-name "~/local/share/php-manual"))
 '(php-search-documentation-function #'php-local-manual-search))
```

### Hint

 * You don't need to use the local manual unless you are offline.
 * `php-search-documentation-function` was added in **PHP Mode 2.0**.
   * Merged PR: [Divide functions for the PHP manual to php.el and php-local-manual.el by zonuexe · Pull Request #663 · emacs-php/php-mode](https://github.com/emacs-php/php-mode/pull/663)
