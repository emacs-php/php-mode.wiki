> Notice: This feature is not actively maintained. See [Unmaintained Features](https://github.com/emacs-php/php-mode/wiki/Unmaintained-Features).

## `php-search-documentation` using local manual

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
