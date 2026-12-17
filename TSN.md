# The Sporting News fork of django-nested-admin

Upstream (theatlantic/django-nested-admin) is dormant. This fork carries the fixes we
need on top of upstream release tags. Our app installs it from a tag such as
`v4.1.6-tsn.1` via Poetry.

- Branch `tsn`: upstream tag plus our patches. To take a new upstream release, rebase
  `tsn` onto it and tag `v<upstream>-tsn.<n>`.
- JS changes must be made identically in `src/` and both `dist/` bundles
  (`nested_admin.js`, `nested_admin.min.js`): we don't run the webpack build.

## Patches

1. Django 5.1+ collapsible inlines (upstream #270): Django wraps collapsible inlines in
   `<details>`, which hid `.djn-items` from nested-admin's direct-child selectors and broke
   drag-and-drop, the "add another" template lookup and positioning. Added `> details >`
   variants of those selectors, and the `inline-heading` class on inline `<h2>` headings.
