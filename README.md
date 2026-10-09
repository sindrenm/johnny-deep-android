# Johnny Deep

A small Android app for launching and testing deep links.

Type a URI and tap **Open link**. Johnny Deep fires it as an `ACTION_VIEW` intent, so you can see which app picks it up
without reaching for `adb` every time.

## Features

- **Open any URI.** Custom schemes like `myapp://profile/42`, plain `https://` links, `mailto:`, `tel:` and so on.
- **Intent flags.** Use the overflow menu next to the button to open the link with `FLAG_ACTIVITY_NEW_TASK`,
  `FLAG_ACTIVITY_SINGLE_TOP` or `FLAG_ACTIVITY_CLEAR_TOP`.
- **History.** Every link you open is saved with a timestamp. Tap an entry to put it back in the text field, or delete
  it (with undo).
- **Error feedback.** If no installed app can handle the link, you get a notice saying so.

Intent extras aren't supported (yet?).
