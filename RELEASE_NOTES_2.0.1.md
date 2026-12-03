# Release 2.0.1

## Fixed

- A link in the survey that leaves it (privacy policy, support chat) opens in an in-app browser (`SFSafariViewController`) with a Close button, so the user can get back to the app. Before, the page opened inside the survey with no way back, and a link asking for a new window did nothing.
- While such a page is open, the survey does not close itself; it closes when the user closes the page.
- Only links the user taps, or links asking for a new window, are opened this way. Redirects and the survey page's own navigation behave as before.

No API changes.
