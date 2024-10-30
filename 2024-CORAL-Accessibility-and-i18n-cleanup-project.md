This project is a major rewrite of the CORAL user interface focused on accessibility, internationalization, and mobile-first responsive layout principles. To reduce maintenance debt, it consolidates CSS, JS, and header and footer templates into the core directory. 

The new UI features a two-level navigation bar, replacing the module switch dropdown.

The update includes all modules, with a few exceptions:
* most of the Reports interface
* EBSCO Knowledgebase integrations
* PIG-related files

Note that the old module-specific CSS files have not yet been deleted. Additional cleanup tasks are listed in [Future Work](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work).

The new UI does not rely on a third-party CSS framework. It incorporates the [Bootstrap Reboot core styles](https://getbootstrap.com/docs/5.2/content/reboot/) and generally follows Bootstrap class naming conventions. The colors are a subset of the [Tailwind CSS palette](https://tailwindcss.com/docs/customizing-colors). The main CSS file includes light and dark color modes, print styles, and forced colors / high contrast mode support.

Details of the accessibility and i18n work are explained below.

## Accessibility

### HTML 5 doctype

Many of CORAL’s accessibility issues cannot be resolved without changing the antiquated `doctype`. CORAL currently uses HTML 4, which does not support ARIA attributes or roles. HTML 5, which was released in 2008, is a prerequisite for almost every accessibility correction.

Since almost every page in CORAL updates parts of the page using XHR, it is essential that we use ARIA to announce changes to the document structure after the page was originally loaded. ARIA is also necessary to label form fields that don’t have visible label text, like inputs that appear in table rows that are labeled by their column headers, and to associate individual fields’ error messages with their inputs.

Screen reader users rely on landmarks to navigate long pages. This is accomplished using semantic HTML 5 section elements or their equivalent ARIA roles. Neither of these is available in HTML 4.

The current branch changes the `doctype` to HTML 5 and eliminates most of the antiquated markup (like `<font>`) that is no longer valid in this version of HTML.

### Layout tables vs. data tables

The second most fundamental problem with CORAL’s markup is that pages are laid out using tables. This is a design pattern that has not been common for over twenty years, and one of the primary reasons it was abandoned is that it makes the pages impossible for screen reader users to navigate.

Screen readers have a feature to read out the column and row headers of the table cell where the user’s cursor is currently located. This is equivalent to running your finger up or over to orient yourself in a printed table. When several tables are nested, the user receives confusing feedback: they may be in “Licensing uploads, status” but they will also hear which row and column they are in for the table that was used to lay out the sidebar and main content areas, as well as a third outer table that was used to create the page margins, and so forth. It is not unusual to see four or five nested tables in CORAL.

The resources module, for example, contains several nested tables surrounding the one real table of search results. In tables that contain sorting arrows in the column headers, the situation is particularly egregious because each column header contains another nested table used to arrange the arrows side by side with the header text.

Because table markup is more verbose than modern layout methods, removing these extra tables results in an extraordinary number of changes to the HTML. In some files, nearly every line has been changed.

The extraneous tables have been removed and replaced with semantic HTML5 elements that have inherent landmark roles: `<header>, <main>, <nav>,` and `<footer>`. The arrow tables have been replaced with CSS rules.

Tables that are correctly used for tabular data now contain proper header markup. Data tables with header rows now have proper header row markup and column `scope` attributes on the header cells. In the body rows, the cells containing the item titles have been marked up as row headings where it made sense to do so. 

There are a handful of tables left to be addressed, mostly in pages with very tangled XHR data responses.

### Headings, landmarks, and skip links

Screen reader users rely on a virtual table of contents assembled using the page’s landmark sections and heading elements. It is also customary to include a skip link as the first focusable item on the page, which allows users to bypass the boilerplate site title and navigation that appears on every page. CORAL previously had none of these.

The layout tables have been replaced with semantic HTML5 elements that have inherent landmark roles: `<header>, <main>, <nav>,` and `<footer>`. Search forms’ containers have been given the role=”search” attribute so that a “Search” landmark also appears in the table of contents.

It is customary to use `<h1>` for the site title, `<h2>` for the individual page’s title, and `<h3>` through `<h6>` for any additional subheadings within the page content. These have been added throughout CORAL.

Every section of the page is now enclosed in a landmark, and long pages can now be navigated by their subheadings. A skip link has been added at the top of the page.

### Hierarchical page titles

The `<title>` element on every page should look like a breadcrumb trail in reverse, beginning with the most specific title data, followed by the section titles, and ending with the site title. For example, when looking at the account details for a specific resource, the title should be something like: `Accounts - [Resource Title] - Resource Module - CORAL`. The titles have been rearranged to follow this pattern. 

Several CORAL interfaces use a JavaScript-based content loading mechanism for the innermost page content. These pages now have logic to prefix the document title with the most specific tab title. However, this is an area for future work, as the title change and `aria-controls` attributes on the navigation links may not be sufficient. See [WAI-ARIA Tab Panel pattern]((https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work#wai-aria-tab-panel-pattern-for-showhide-page-contents-testing-needed)) in [Future Work](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work)).

### Buttons

Most links with `href` attributes beginning with `javascript:`, or `onclick` handlers instead of `href` attributes, have been converted to `<button>` elements. In general, when something is intended to open a modal dialog or trigger some other action on the page rather than taking the user to a different page, `<button>` is the correct element. Other options announce the wrong role, display the wrong cursor, or lack full keyboard support; see https://www.buttoncheatsheet.com/ for comparisons.

### Show/hide toggles

Most show/hide controls have been converted to [`<details>` and `<summary>` elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details) to simplify keyboard and screen reader support.

### Form labels

There are numerous form fields in CORAL that did not have properly associated labels. While most inputs did have a visible `<label>` tag nearby, the label’s `for` attribute and the input’s ID were different, making them useless to screen reader users. These mismatched IDs have been corrected, and labels have been added where they were missing entirely.

Some forms that appear inline with existing data, such as adding a new row to a table, did not have labels at all. These now have `aria-label` attributes, or in tables, `aria-labelledby` attributes using the column headers as labels.

Every form input in CORAL now has a programmatic label, whether visible or not. However, in some cases where labels were missing, the community will need to review the new labels to make sure they accurately reflect the nature of the input.

### Required form fields

Form inputs that are required now have the `required` attribute for screen reader support.

### Tooltips

A handful of forms included icons with tooltips containing additional help text. This text is now shown below the relevant form fields with `aria-describedby` associations. The tooltips have been removed.

### ARIA associations for form fields’ error messages

Most form fields already had an associated error message nearby. These have been explicitly associated with the inputs using the `aria-describedby` attribute.

### ARIA live regions for error messages and search result update feedback

In some cases where the page data is refreshed in place, like search results, there are placeholders for error messages and status updates. These have been given `role="status"` attributes to turn them into ARIA live regions so that screen reader users will receive a polite announcement of the updated content.

### ARIA pagination pattern for search results page numbers

In modules that show paginated tables, the list of page numbers is now written as follows:

* Wrap the list in `<nav>` and use an unordered list for individual items. The `<nav>` tag should have an aria-label attribute, and the label should serve to distinguish this from the main navigation menu.
* User `aria-current="page"` on the current page link or the element containing the currently selected letter, if it is not marked up as a link.
* On each page number link, use `aria-label` to prefix the numeric page number with the word "page" (that is, do not allow the page numbers to be read as a sequence of numbers without context). Example: `aria-label="Page [N]"`
* Use `aria-label="first page, page [N]"` on the link to the first page and `aria-label="last page, page [N]"` on the link to the last page

### Replace JS-based side navigation with URL query parameters

The following pages have been updated to use URL query parameters for the links in the left side navigation menu rather than JavaScript-based tab panels.

* `/resources/admin.php`
* `/resources/queue.php`
* `/resources/resource.php`
* `/usage/publisherPlatform.php`

This ensures that the browser recognizes each tab as a new page and reads the updated data via screen reader.

Some pages still use the JS-based tab show/hide pattern; see the WAI-ARIA Tab Panel section in Future Work.

### Color contrast

Areas with insufficient color contrast have all been corrected. In pages with the blue left-hand sidebar navigation, the selected page had a very light blue background; this is now darker. Some pages contained lighter gray text in form instructions that is now closer to the normal text color. On the splash page, the text names of the modules were also too light.

### Dark mode, forced colors, and Windows High Contrast Mode support

The new branch includes a full dark mode with a toggle near the account and logout links to allow users to change color modes. OS-level dark theme preferences are honored, but can be overridden using the UI toggle. 

OS-level forced colors and Windows High Contrast Mode are supported with a handful of styles to substitute borders for background colors used to distinguish navigation and content regions of the page.

### Alt text for images

Icons now have alt text. Font Awesome icons (which are not image files) have either ARIA labels or `.visually-hidden` text equivalents.

### Eliminate inline styles

The style attribute appears frequently throughout CORAL, often used to set inputs’ widths in pixels or override a text size or color. Most of these have been removed in favor of the centralized stylesheet. Any remaining style attributes should be removed as part of the future work.

## i18n

### Labels and `<select>` options marked for translation

While cleaning up form labels, I discovered quite a few strings in the labels and form options that were not marked for translation. These are now wrapped in `gettext()` functions.

### Variables in phrases using `sprintf()` instead of concatenation

There are numerous places in CORAL where strings are assembled sequentially assuming English grammar, like `"updated on" + [date] + "by" + [user]`. A handful of these phrases have been refactored using `sprintf()` syntax for variable placeholders. Most of these have been left for future work, marked as `TODO: i18n placeholders`.