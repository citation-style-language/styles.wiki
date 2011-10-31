# Style Requirements

Styles that are submitted to the style repository must conform to the following requirements:

1. File names should consist solely of lowercase roman letters (a-z), digits (0-9), single hyphens to separate words (-), and a ".csl" extension (e.g., "journal-of-results.csl" instead of "journalofresults.csl" "JournalOfResults.csl", "journal of results.csl" or "journal_of_results.txt").
2. For the style ID (set with ```<id/>```), use http://www.zotero.org/styles/file-name (replace *file-name* with the actual file name, without the ".csl" extension, e.g. http://www.zotero.org/styles/apa for _apa.csl_).
3. The style link (set with ```<link href="..." rel="self"/>```) must correspond to the style ID (e.g., ```<link href="http://www.zotero.org/styles/apa" rel="self"/>```).
4. Include a license (set with the ```<rights/>``` element) that permits sharing (most styles use the Creative Commons Attribution-Share Alike 3.0 License). E.g., use ```<rights>This work is licensed under a Creative Commons Attribution-Share Alike 3.0 License:
http://creativecommons.org/licenses/by-sa/3.0/</rights>```
5. If your style is largely derived from an existing style, mark the original style as a template by including a link to it in the info section of your style, e.g. ```<link href="http://www.zotero.org/styles/original-style" rel="template"/>```
6. Make sure that your style [[validates|Validation]] against the CSL schema.

Finally, while not a strict requirement, we prefer XML that is indented with 2 spaces per level.