VS Code is a powerful text editor and IDE for CSL style development. Many useful features can be enabled by installing the [XML language support plugin](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-xml) from RedHat.

In particular, opening your VS Code user settings file (`settings.json`) and adding the following code will show macro and locale names in the outline view for the CSL file. See [here](https://github.com/redhat-developer/vscode-xml/blob/main/docs/Symbols.md#xmlsymbolsfilters) for details.


```json
{
    "xml.symbols.filters": [
        {
          // match any file ending with .csl extension
          "pattern": "**/*.csl",
          "expressions": [
            {
              // keep the value of the attribute "name" on the same line
              // as the "macro" element, and don't show the attribute name
              "xpath": "//macro/@name",
              "inlineAttribute" : true,
              "showAttributeName": false
            },
            {
              // keep the value of the attribute "name" on the same line
              // as the "macro" element, and don't show the attribute name
              "xpath": "//locale/@xml:lang",
              "inlineAttribute" : true,
              "showAttributeName": false
            },
          ]
        }
      ]
}
```