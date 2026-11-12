### What Are Conversion Specifiers?

Some settings are handed over to Motion, which replaces sequences starting with `%` in them every time it uses them: `%Y` becomes the year, `%t` the camera id, `%f` the path of the saved file, and so on. The full list is in Motion's documentation: [Conversion Specifiers](https://motion-project.github.io/motion_config.html#conversion_specifiers).

This applies to these settings in motionEye:

* *Text Overlay* → *Left Text* and *Right Text*, when set to *Custom text…*
* *Still Images* → *Image File Name*
* *Movies* → *Movie File Name*
* *Motion Notifications* → *Web Hook URL* and *Run a command*
* *File storage* → *Web Hook URL* and *Run a command*

### A Literal `%`

As every `%` starts a conversion specifier, write `%%` where a plain `%` is meant: Motion turns `%%` into `%`.

### Digits After `%`

Motion reads digits right after a `%` as a field width, and the character after them as the specifier. For example, in `cmnd=power1%20on` it takes `%20o`: the threshold (`%o`), padded to 20 characters, so the text becomes `cmnd=power1                1500n`.

This matters for URLs and commands with percent-encoded characters like `%20` (space) or `%2C` (comma): write them as `%%20` and `%%2C`. Encodings starting with a letter, like `%C3` in `%C3%A9` (é), are read as specifiers too (`%C` is the event text), so they need `%%C3%%A9`.

### Web Hook URLs

Since motionEye 0.45.0 ([#3549](https://github.com/motioneye-project/motioneye/pull/3549)), motionEye does this for the *Web Hook URL* settings itself: a `%` followed by a digit and a hexadecimal digit, as in `%20` or `%2C`, is written to Motion as `%%`, and the settings show the URL as it was entered. Motion's own specifiers, like `%t`, stay as they are. Encodings starting with a letter, like `%C3`, are not changed, as they cannot be told apart from Motion's specifiers; write them as `%%C3` yourself.
