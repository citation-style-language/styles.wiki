# Validation

Validation is the most important form of quality control for styles and [[locales|https://github.com/citation-style-language/locales/wiki]]. Only styles and locales that are valid XML and conform to the CSL schema can be expected to work correctly with all CSL-compatible applications.

## csl-validator.js

The easiest way to validate styles and locale files is online at [[http://simonster.github.io/csl-validator.js/]]. Just paste in your style or locale and click the "Validate" button to validate against the CSL 1.0.1 schema. If there aren't any validation errors you will get the message "Validation successful.".

## Validator.nu

You can also use [[Validator.nu|http://validator.nu/?schema=https%3A%2F%2Fgithub.com%2Fcitation-style-language%2Fschema%2Fraw%2Fv1.0.1%2Fcsl.rnc&parser=xml&laxtype=yes]]:

  - Select your style or locale. You can provide an URL if your style/locale is accessible online (the "Address" option), select the file on your computer ("File Upload"), or copy and paste the complete code into the text box ("Text Field").
  - Enter the URL to the CSL schema in the "Schemas" text field. For CSL 1.0.1, this is https://github.com/citation-style-language/schema/raw/v1.0.1/csl.rnc. To validate styles in the older CSL 1.0 and 0.8.1 formats, use https://github.com/citation-style-language/schema/raw/v1.0/csl.rnc or https://github.com/citation-style-language/schema/raw/v0.8.1/csl.rnc, respectively.
  - In the "Parser" drop-down menu, select the "XML; don't load external entities" option. Also check the "Be lax about HTTP Content-Type" check-box.
  - Click the “Validate” button. If the style/locale is valid, you will get the message “The document validates according to the specified schema(s) and to additional constraints checked by the validator.”, or, if the style/locale is invalid, "There were errors.". Warnings can be ignored; only errors are important.

An example of a filled out validation form can be seen [[here|http://validator.nu/?doc=http%3A%2F%2Fwww.zotero.org%2Fstyles%2Fapa&schema=https%3A%2F%2Fgithub.com%2Fcitation-style-language%2Fschema%2Fraw%2Fv1.0.1%2Fcsl.rnc&parser=xml&laxtype=yes&showsource=yes]].

## Other Validators

You can validate your style/locale with any tool that offers XML validation and supports the RELAX NG Compact schema language. Examples are the editors [[Emacs|http://www.gnu.org/software/emacs/]] (when used with the [[nXML addon|http://www.thaiopensource.com/nxml-mode/]]) and the commercial [[oXygen XML Editor|http://www.oxygenxml.com/]] (both offer real-time validation), and the command-line utilities [[Jing|http://www.thaiopensource.com/relaxng/jing.html]] and [[RNV|http://www.davidashen.net/rnv.html]].