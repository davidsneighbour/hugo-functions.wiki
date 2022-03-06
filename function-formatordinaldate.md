# [formatOrdinalDate](layouts/partials/func/formatOrdinalDate.html)

_since 1.0.6_

## Description

Golang's $date.Format is unable to add ordinal suffixes to dates (like 1st, 2nd, 3rd, 4th). Let’s not judge Golang for that. This function returns a formatted string with this suffix replaced.

## Example

```golang
<span title="{{-
  with partialCached
    "func/formatOrdinalDate" (
        dict
            "format" "January 2%s, 2006 at 15:04 UTCMST:00"
            "date" .Lastmod
    )
  -}}
  {{- . -}}
{{- end -}}">
```

The `%s` in the date formatting string will be replaced with the proper ordinal.

## Links

- [Read about it on my weblog](https://kollitsch.de/blog/2021/print-ordinal-date-suffixes-in-gohugo/).
