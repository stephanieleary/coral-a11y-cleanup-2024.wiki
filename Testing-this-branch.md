While you are welcome to run [accessibility tests](https://wiki.evergreen-ils.org/doku.php?id=accessibility:testing) on the new interface, we are more interested in making sure that the UI changes haven't broken CORAL functionality.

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