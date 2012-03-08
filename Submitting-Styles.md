# Submitting Styles

Once you have made sure that your (modified) style [[validates|https://github.com/citation-style-language/styles/wiki/Validation]] and meets our [[style requirements]], you can submit your style for inclusion in the style repository. Submitting can be done in several ways.

## Edit a Style using the GitHub Website

This is the preferred option for users that are unfamiliar with using ```git``` and only wish to submit edits to an existing style. Using this option saves us time and effort.

1. Create a GitHub.com account and sign in.
2. Go to https://github.com/citation-style-language/styles, and find the style you want to change (dependent styles are stored in the "dependent" directory)
3. Click on the style name, which will bring you to a page like https://github.com/citation-style-language/styles/blob/master/apa.csl
4. Click the "Fork and edit this file" button. This will open a code editor, allowing you to make your changes (e.g. you can copy and paste your modified style into this window).
5. Once you have made your changes in the "Code" tab, and previewed them in the "Preview" tab, click the "Propose File Change" button.
6. In the next window, provide a description of the changes you've made. When finished, click "Send pull request".

Based on your GitHub notification settings, you will now automatically receive updates when your changes have been accepted, or when the CSL team has comments or questions about your changes.

See also https://github.com/blog/844-forking-with-the-edit-button

## Create a 'gist'

If you wish to contribute a new style and are unfamiliar with using ```git```, you can create a gist. This is the simplest option, but requires more work on our part.

Visit http://gist.github.com, and paste the style code into the text box. Give the style a name ("name this file...") and click the "Create Public Gist" button. Copy the URL of the gist (e.g. https://gist.github.com/1320111), and include it in your message to us. You can either start a new discussion in the [[Citation Styles section of the Zotero forums|http://forums.zotero.org/11/]], or [[create a new GitHub issue|https://github.com/citation-style-language/styles/issues/new]] in the _styles_ repository.

## Use a git Client

Using a ```git``` client is slightly more complicated, but is more convenient for us than when you create gists, and quicker if you want to submit (changes to) a large number of styles.

Start by [[forking|http://help.github.com/fork-a-repo/]] the [[style repository|https://github.com/citation-style-language/styles]]. Commit your changes, and create a [[pull request|http://help.github.com/send-pull-requests/]]. You can use your git client of choice, but we can recommend [[SmartGit|http://www.syntevo.com/smartgit/index.html]].