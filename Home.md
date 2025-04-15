_This project has now been merged into [CORAL 2025.04](https://github.com/coral-erm/coral/pull/791)._

This project is a major rewrite of the CORAL user interface focused on accessibility, internationalization, and mobile-first responsive layout principles. To reduce maintenance debt, it consolidates CSS, JS, and header and footer templates into the core directory. 

The new UI features a two-level navigation bar, replacing the module switch dropdown. It does not rely on a third-party CSS framework. It incorporates the [Bootstrap Reboot core styles](https://getbootstrap.com/docs/5.2/content/reboot/) and generally follows Bootstrap class naming conventions. The colors are a subset of the [Tailwind CSS palette](https://tailwindcss.com/docs/customizing-colors). The main CSS file includes light and dark color modes, print styles, and forced colors / high contrast mode support.

See [Accessibility and i18n changes](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Accessibility-and-i18n-changes) for details of the work that is included in this branch and [Testing this branch](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Testing-this-branch) for ways to help test it.

The update includes all modules, with a few exceptions:
* most of the Reports interface
* EBSCO Knowledgebase integrations
* PIG-related files

Note that the old module-specific CSS files have not yet been deleted. Additional cleanup tasks are listed in [Future Work](https://github.com/stephanieleary/coral-a11y-cleanup-2024/wiki/Future-Work).

## Code

branch: [coral-a11y-cleanup-2024](https://github.com/stephanieleary/coral-a11y-cleanup-2024/commits/coral-a11y-cleanup-2024/)