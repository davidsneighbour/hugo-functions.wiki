# [getReadingTime](layouts/partials/func/getReadingTime.html)

_since 1.0.0_

```golang
{{- $readingtime := partial "func/getReadingTime" . -}}
```

- Context: a dictionary containing at least `.Content` to be counted.
- Returns: a dict with `minutes` (int), `seconds` (int), `words` (int)

**Configuration**

```toml
[readingtime]
wordsperminute = 220.0
minutesandseconds = true
```

Configuration options in `data/dnb/functions/config.toml`:

- wordsperminute (default 220.0) - Words that are read per minute. This must be a float value, not an integer! (no quotation marks and at least ending in .0 to typecast it as float)
- minutesandseconds (default true) - should the function return minutes and seconds or only minutes (the latter will be rounded up for the seconds in addition)
