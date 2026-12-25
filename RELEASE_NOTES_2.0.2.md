# Release 2.0.2

## Changed

- `healthCheck` reports `false` when the survey was already shown and display once blocks it, the same as on Android. Before, it reported `true` while `show` ended with `.displayOnce`. If your app has more than one survey, pass the `code` of the survey you are about to show.

No API changes.
