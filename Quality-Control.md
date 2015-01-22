_Here we keep track of problematic CSL code patterns we have observed in the wild, and provide information on how they can be detected and corrected._

## Spaces if second field is flushed

If the second field in the bibliography is flushed, then it should not have a space as a prefix.

**Search patterns**

    <bibliography[^>]*second-field-align="flush"[^>]*>.*<layout[^>]*>\r\n\s*<text variable="citation-number"[^>]*/>\r\n\s*<text[^>]*prefix=" "

**Fix**

Delete `prefix=" "` by hand, but it seems possible to automatically delete the last prefix attribute in this pattern. No, critical case found. Moreover, no case with a different prefix beginning with a space found.

**History**

2015-01: [#1349](https://github.com/citation-style-language/styles/pull/1349) and [#1346](https://github.com/citation-style-language/styles/pull/1346) : ca. 39 matches


## Adjacent spaces from suffix and prefix

...

**History**

2015-01: [#1301](https://github.com/citation-style-language/styles/issues/1301)