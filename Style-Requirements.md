# Style Requirements

Styles that are submitted to the style repository must conform to the following requirements:

1. Make sure that your style [[validates|Validation]] against the CSL schema.
2. Use only lowercase roman letters (a-z), digits (0-9) and, to separate words, single hyphens (-) for the file name, and use a ".csl" extension (e.g., "journal-of-results.csl" instead of "journalofresults.csl" "JournalOfResults.csl", "journal of results.csl" or "journal_of_results.txt").
3. For the style ID (set with ```<id/>```), use http://www.zotero.org/styles/**file-name** (replace **file-name** with the actual file name without the ".csl" extension, e.g. http://www.zotero.org/styles/apa for _apa.csl_).
4. The style link (set with ```<link href="..." rel="self"/>```) must correspond to the style ID (e.g., ```<link href="http://www.zotero.org/styles/apa" rel="self"/>```).
5. Include a license (set with the ```<rights/>``` element) that permits sharing (most styles use the Creative Commons Attribution-Share Alike 3.0 License). E.g., use ```<rights>This work is licensed under a Creative Commons Attribution-Share Alike 3.0 License:
http://creativecommons.org/licenses/by-sa/3.0/</rights>```
6. If your style is largely derived from an existing style, mark the original style as a template by including a link to it in the info section of your style, e.g. ```<link href="http://www.zotero.org/styles/original-style" rel="template"/>```
7. Did we already ask you to [[validate|Validation]] your style?