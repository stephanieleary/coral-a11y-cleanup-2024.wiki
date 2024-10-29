## Accessibility

### Eliminate large modals; replace smaller modals with `<dialog>`

Modal windows are pervasive throughout CORAL. Because modal windows’ titles are not announced to screen reader users, these are confusing and difficult to navigate for people with vision impairments. The modal windows’ size is usually set to a specific pixel height and width, which makes them difficult to use on mobile devices.

Long forms, like New Resource and Import Configuration, should be moved to separate pages with their own URLs. These forms are too large to fit comfortably in modal windows, and users who visit these forms frequently might appreciate being able to bookmark them. We will need to decide what to do about state management when these forms are submitted. Generally, for a form adding a new item, it is best to take the user to the editing interface for the newly created item and include a link back to the index page. For editing forms, we should refresh the editing form with a status message and a clearly identifiable button to close the form. While we could move directly to the index page and include a status message on successful edit form submission, it is best to allow the user to choose their path explicitly.

Shorter modal forms can be replaced with the `<dialog>` element, which includes native support for screen reader announcements, focus management, and mobile window sizes. Dialog sizes should be defined using [viewport units](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Sizing_items_in_CSS#viewport_units) instead of pixels.

This involves replacing jQueryUI dialog invocations, since jQueryUI does not yet support `<dialog>`.

### ARIA descriptions for unique action link/button names

All table row action links or buttons need to specify which item the action relates to. For example, rather than “Add,” “Edit,” or “Delete,” screen reader users should hear something more specific: “Edit John Doe,” or “Remove Harvard University Press.” 

This can be accomplished by adding either an `aria-label` or an `aria-describedby` attribute to the `<a>` or `<button>` element for the action. Do not place the attributes on the inner icon, if there is one, and do not mix both techniques; one is sufficient. 

_Do not use title attributes in addition to the ARIA attributes._

**For icon buttons:** add `aria-label` attributes that include the name of the item. This takes the place of the `alt` attribute that would normally be used on an `<img>` element. Use `sprintf()` syntax to include the name of the item and allow translators to rearrange the grammar as needed.

See `licensing/ajax_htmldata.php`, around line 1228 for an example.

**For text links or buttons:** add `aria-describedby` attributes pointing to the ID of an element containing the name of the item. The table cell containing the item’s name should have a unique ID attribute that can be used in the `aria-describedby` attributes of the buttons. This will almost always be the `<th>` element with the `scope="row"` attribute, but make sure this contains the human-readable name of the item rather than a numeric ID. The numeric ID can be used in the composition of the item name ID attributes to ensure that these are unique.

See `licensing/ajax_forms.php`, around line 415 for an example.

Note that some acceptance tests specify button text (e.g. “remove resource”). These tests will need to be updated to use class or ID selectors after the text has been modified to be specific to each item.

### Title attributes and duplicate announcements

Many action images have title attributes duplicating their `alt` attributes or `aria-label`s. These can cause screen readers to announce the text twice, since the title attribute is used in the assembly of both accessible names and accessible descriptions.

The `title` attribute can be present on elements whose parent element has an `aria-label`. (For example, an image inside a link can retain its `title` attribute if the link has an `aria-label`.) Otherwise, the `title` attribute should be removed.

### WAI-ARIA Tab Panel pattern for show/hide page contents (testing needed)

The following pages have been updated to use URL query parameters rather than JavaScript-based tab panels.

* `/resources/admin.php`
* `/resources/queue.php`
* `/resources/resource.php`
* `/usage/publisherPlatform.php`

Some pages still use a side-oriented tabbed navigation UI that refreshes the main content area depending on the link selected. Since this doesn’t refresh the entire page, screen reader users need to be made aware that the page contents have changed. 

The document title does update, which is not typical of tabbed interfaces and may mitigate the issues. We have also set the `aria-controls` attribute to the ID of the updated content, and the `aria-current` attribute is set on the selected menu item. These measures may not be sufficient. Testing with screen reader users should determine whether we should replace the `nav` role with the WAI-ARIA `tablist` role, and whether we need to move the user's focus to the title of the changed content area.

See [https://www.w3.org/WAI/ARIA/apg/patterns/tabs/examples/tabs-manual/](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/examples/tabs-manual/) for details on the ARIA attributes that need to be added to the links and the content area. Keyboard interactions are not essential here, but if added, they should use up/down arrows (following the vertical orientation of the links) rather than the left/right arrows shown in this demo, where the links are presented horizontally.

**Search for:** `TODO: WAI-ARIA Tab Panel`

Affected pages: 

* `/licensing/license.php`
* `/management/license.php`
* `/organizations/orgDetail.php`

User testing is needed to determine whether these pages should be updated to use the URL query parameter pattern or the WAI-ARIA tab pattern.

### ARIA for sorted data tables

In tables with sort functions, the column header of the current sort option should have the [`aria-sort` attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-sort). Values are `ascending` or `descending`. This attribute should be present on the header of the default sorted column when the user has not selected a different sort option.

Example:

`<th scope="col" aria-sort="ascending">Organization Name<span class="arrows">...</span></th>`

**Search for:** `class='arrows'`

### `<select>` elements with empty options should have text

In `<select>` dropdowns where there is an empty `<option>`, the value can remain blank, but the option should have explanatory text, like “none” or, even better, something more specific, like “No organizations selected.” 

**Search for:** `<option value='' selected></option>`

### Remove `onchange` functions from `<select>` elements

In search form sidebars, many `<select>` elements have an `onchange` event that updates the search form. The user should be able to make selections without updating the page. Refreshing the search results should happen only when the user has pressed one of the search buttons.

### Use `<input>` types other than text where appropriate

The `<input>` element has several types other than `"text"` that we should use wherever the data calls for them:

* `"search"` for search keywords
* `"email"` for email addresses
* `"url"` for URLs
* `"tel"` for telephone numbers

See [https://better-mobile-inputs.netlify.app/](https://better-mobile-inputs.netlify.app/) for demonstrations.

Note that the `type="date"` input is very problematic, and we should *not* replace the datepicker with `type="date"` for now. Instead, we need a different datepicker.

### Replacing the datepicker

The current datepicker, based on jQueryUI, is not keyboard accessible. We need to replace it with one of the following (in order of preference):

* [wc-datepicker](https://sqrrl.github.io/wc-datepicker/)
* [WhatSock datepicker](https://whatsock.com/Templates/Datepickers/index.htm)
* [Duet Datepicker](https://duetds.github.io/date-picker/)

Note that there are functions in `coral/common/common_directory.php` that convert date formats between those used by the datepicker and those expected by the database; these should be updated to match the new datepicker.

* `create_php_date_format_from_js_format()`
* `create_date_from_js_format()`

There is also a script in the central `templates/footer.php` file that establishes the date format set in the configuration file.

### Using color to indicate status

In workflow task lists and some financial data tables, background colors are used to indicate the item’s status. We need to ensure that color is not the only thing distinguishing one status from another, and that all background/text color combinations meet minimum contrast requirements.

### Workflow steps as checkbox tasks

The workflow steps have awkward buttons to mark items as complete. Completed items appear with a different background color; otherwise, the absence of the buttons is the only visible indicator that these tasks are finished. The tasks should be presented as a list of checkboxes to make it clearer how to interact with the tasks and which ones have been finished.

### Remaining layout tables

The remaining tables marked as `TODO: eliminate nested tables` or `TODO: eliminate tables` should be removed. The `pig_*.php` files have not been altered, and should have their layout tables removed to match the corresponding file in the main interface.

### Empty table headers

Tables that contain action buttons in the last column often have empty column headers. These headers must contain text like “Edit” or “Actions.” We can style it as visually hidden if we wish, but making the text visible can be helpful for those with cognitive disabilities.

The accessibility cleanup branch contains a few corrections, but many empty headers remain.

### Nested interactive controls

In some places, like the Aliases and Organizations tables in the Add New Resource modal form, there are `<input>` elements nested inside `<a>` elements. The script that handles adding new alias and organizations relies on the presence of the outer link tag when replacing the “Add” input with the “close” image. The markup should be adjusted so the link tag does not appear when the “Add” input is present, only the “close” image.

## i18n

See [Guidelines for Developing a Multilingual Interface](http://hcibib.org/multilingual/guidelines.htm) for general advice. The [Unicode CLDR](https://cldr.unicode.org/) should be used wherever possible for dates, times, calendars, currency, and other locale-specific formatted data. See [`globalize.js`](globalize.js) for one possible implementation.

### Form inputs should not appear in the middle of sentences

There are a few forms where the inputs appear in the middle of a sentence or phrase, such as “send me a reminder every [input] days” in `organizations/ajax_forms.php`. We should either rearrange the form so the label is completely separate, to be more consistent with other inputs, or use `sprintf()` placeholders to allow translators to insert the input wherever is grammatically appropriate.

### Variables in phrases should use `sprintf()` instead of concatenation

Numerous strings in CORAL have variables concatenated with localized strings. This assumes that a translated phrase will be in the same order as the English string, which is not always the case. We should use `sprintf()` with placeholders for the variables to allow translators to place the variables wherever is most grammatically appropriate.

**Search:** `TODO: i18n placeholders`

### “Starts with” search links should use local alphabets

In search form sidebars, the “starts with” option uses the PHP `range()` function to print the English alphabet A-Z. There is no equivalent PHP function to automatically print the alphabets of other languages. The most straightforward way of supporting other languages’ alphabets is to have a configuration file containing an array of letters for each locale. We may also use the [CLDR collation rules](https://www.unicode.org/reports/tr35/tr35-collation.html#Contents).

Since collections may include resources with titles in other languages, we might consider including a language dropdown above the alphabet to allow searching those resources by first letter.

### Display name formats should respect locale

In `templates/header.php`, the user’s display name is assumed to be `$firstname . ' ' . $lastname`. This is not how names are formatted in all languages. See [https://developer.apple.com/documentation/foundation/personnamecomponentsformatter](https://developer.apple.com/documentation/foundation/personnamecomponentsformatter) for a table of examples with formatted names from several languages.

The CORAL database does not currently support other name components.

The most straightforward way of supporting multicultural names is to have a configuration file containing a string to be used in `sprintf()` containing appropriate name component variables for each locale, all of which should be superseded by a display name setting chosen by the user.

See also the [CLDR Person Names section](https://www.unicode.org/reports/tr35/tr35-personNames.html#Contents) and [deriving the name order](https://www.unicode.org/reports/tr35/tr35-personNames.html#derive-the-name-order).

### Address formats should respect locale

See [Designing address forms for everyone, everywhere](https://ux.shopify.com/designing-address-forms-for-everyone-everywhere-f481f6baf513) and the notes on [administrative levels in addresses in MDN’s input autocomplete documentation](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete#administrative_levels_in_addresses).

### Abbreviated month names should respect locale

In `usage/common.php`, `numberToMonth()` contains a list of three-letter abbreviated month names. These should respect the user’s locale. See [`PHP date("M")`](https://www.php.net/manual/en/datetime.format.php) and [CLDR Dates](https://www.unicode.org/reports/tr35/tr35-dates.html#Contents).

### AM/PM options should respect locale

In `resources/directory.php`, there is a `<select>` dropdown containing “AM” and “PM” options in `buildSelectableMeridian()`. These should respect the user’s locale. See [`PHP date("A")`](https://www.php.net/manual/en/datetime.format.php) and [CLDR Dates](https://www.unicode.org/reports/tr35/tr35-dates.html#Contents).

![Date formats around the world according to CLDR](https://preview.redd.it/hgygeuib7ci61.png?width=1080&crop=smart&auto=webp&s=7bb5f5a25d19433435c098829ae4a1d2154e054f)

([source](https://www.reddit.com/r/ISO8601/comments/ln33j2/datetime_format_by_region_visualised_v3_thanks/))

## General cleanup

### Consolidation of duplicate forms

Each module contains its own `admin.php` file that includes, among other things, user management. Each of these has its own copy of a modal form to edit users. Organizations and Resources also have identical forms for adding contacts. These should be consolidated into one form located in the central CORAL files that can be accessed from any module.

Other duplicates should be considered for consolidation. For example, `licensing/license.php` and `management/license.php` contain nearly identical logic.

### `common.js` consolidation

Most modules have a `common.js` file that contains essentially identical functions. Very few parts of these files are actually specific to their modules. These files should be consolidated into the central `/js/common.js` file.

### Removal of unused JS and CSS files

This refactoring project has made all modules’ CSS files obsolete, as well as the local copies of JS files that are now housed in the main `/js` directory. These files can be removed, but testing will be needed to ensure that we haven’t missed any essential styling that was specific to a single module.

### Form input keyboard support

There are numerous JS functions binding the Enter key to various form input fields. Instead, we should make sure there is a `<form>` tag with an action surrounding the inputs, and that there is a `<button>` or `<input>` with the `type="submit"` attribute. This will ensure that forms are submitted via the keyboard without extra JavaScript.

**Search for:** `e.keyCode == 13`

### Eliminate `&nbsp;` and `<br />`

Non-breaking spaces and break tags should be eliminated in favor of semantic paragraphs and lists. When space is needed between things like form labels and their inputs, or `required` markers, we should use CSS logical margin/padding properties, which flow with the direction of text.

In error message areas, the presence of whitespace interferes with the `:empty` pseudoclass.

### Replace Silk Icons

The Silk icon set is very dated, and the images do not scale well for high resolution screens. The project already includes Font Awesome icons. We can replace the current icon images with scalable font-based icons by searching `.gif` and replacing.

### Align date, time, money, and numeral table columns

The new CSS file includes the `.numeric` class for table cells that contain numeric data that should be aligned to the right. This class also sets some font variation properties to ensure that numerals are aligned vertically for easy comparison. The `.end` class is also available for any non-numeric data that should be right-aligned but does not need the extra font variations.

These classes have not yet been applied to all tables.