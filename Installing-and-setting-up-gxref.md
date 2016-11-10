# Installation

## Using package.el

Gxref is now available on MELPA.  Once you
get [MELPA](https://melpa.org/#/getting-started) set up, you can
install gxref by typing


```
M-x package-install RET gxref RET
```

## Manual Installation

If you prefer to install manually, clone the [repository][repository], and add it to
your load path, or just download gxref.el from the repository and put
it in a directory that is already in your load path.


## <a name="setup"></a>Setting up.

Add something like the following to your init.el file:

```elisp
(add-to-list 'xref-backend-functions 'gxref-xref-backend)
```

This will add gxref as a backend for xref functions. The backend will
be used whenever a GNU Global project is detected - that is, whenever
a GTAGS file exists at the current directory or above it, or an
explicit project [was set](setting_project).
