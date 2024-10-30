While you are welcome to run [accessibility tests](https://wiki.evergreen-ils.org/doku.php?id=accessibility:testing) on the new interface, we are more interested in making sure that the UI changes haven't broken CORAL functionality.

You may [file issues](https://github.com/stephanieleary/coral-a11y-cleanup-2024/issues) and [make pull requests](https://github.com/stephanieleary/coral-a11y-cleanup-2024/pulls) directly to this branch.

## Areas to concentrate on

* Form validation
* Dialog open/close behavior
* Add, edit, and delete buttons

We are most interested in testing the modules where we had little test data to work with:

* Licensing
  * Expression comparisons
  * Calendar
* Management
* Usage

Also note any pages where the footer copyright statement and logo do not appear; this is a sign that PHP execution stopped somewhere before the end of the page.

## Code review

If you are reviewing this branch at the code level, I encourage you to take it [one commit at a time](https://github.com/stephanieleary/coral-a11y-cleanup-2024/commits/coral-a11y-cleanup-2024/). The complete diff is overwhelming due to the amount of table markup that has been removed.

## Easy fixes

Several of the issues listed in [Future Work](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work) would be relatively easy for anyone with HTML experience to work on. Feel free to edit the files and pull request your changes if you spot something you can fix!

* [empty `<select>` options](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work#select-elements-with-empty-options-should-have-text)
* [specific `<input>` types](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work#use-input-types-other-than-text-where-appropriate)
* [empty table headers](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work#empty-table-headers)
* [Eliminate `&nbsp;` and `<br />`](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work#eliminate-nbsp-and-br-)

For those with PHP knowledge, the phrases marked with `TODO: i18n placeholders` comments need to be rewritten in `sprintf()` syntax.