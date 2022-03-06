# [printCommentHeader](layouts/partials/func/printCommentHeader.html)

_since 1.0.5_

```golang
{{ partial "func/printCommentHeader.html" "Start of section x" }}
```

will print

```html
<!--############################################################################
    # Start of section x
    ############################################################################-->
```

This function will return nothing if the environment is set to production.
