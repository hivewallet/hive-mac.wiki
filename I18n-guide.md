## For Hive developers

### Adding a new language

* in Xcode, select the Hive project in the file inspector (the item at the top)
* in the "Info" tab, under "Localizations", click the "+" and select a language from the list
* unselect the 4 Info.plist files at the end (they're plist files from libraries like BitcoinKit, we don't want to touch those)
* confirm and commit

### Adding a new XIB

When adding a new XIB file, remember to:

* mark it immediately as localized (in the right sidebar), so that it's added to the `en.lproj` directory
* add or generate a .strings file for it and make sure it's also localized

### Regenerating the original .strings files

This needs to be done every time we want translators to update the translated files, probably before every release.

* run the `./generate_strings.sh` script

### Updating the translated .strings files

Well I haven't figured out that part yet... TODO: `man ibtool`, `/incremental`. The problem is that we need to somehow merge changes from the original (English) files with the existing translations.

### Updating the translated XIB files

This needs to be done before the release, after translators send updated .strings files or even if they don't. Otherwise all UIs except English won't include any changes that were made recently and it will be a big mess.

This should be simple though:

* run the `./update_xibs.sh` script


## For translators

### Updating translations on Transifex

We use [Transifex](transifex.com/projects/p/hive-osx) service to manage our translations. It lets us easily see what's translated and what isn't, what the translation progress is for each language, and lets people submit translations to us easily without having to know how to use GitHub or git.

To start translating, first you need an account there. Click "create free account" and complete the registration form. Then choose a language you want to help us with and request to be added to the language team. This should be approved automatically. Then, once you're on the language page (e.g. [German](https://www.transifex.com/projects/p/hive-osx/language/de)), scroll through the list to see which files are translated and which aren't. Pick one that isn't translated 100%, select it and click "Translate now". You will be brought to the main translation interface.

Once you're there, you will see a list of all entries from that file (English original + translated version). The translated ones have a checkmark √ on the left. You can look through the list to find the untranslated ones, or better, click the "untranslated" tab in the top right to show only the untranslated entries and hide the rest.

Then, simply go through them one by one, and for every entry fill the translated version field. After editing an entry press "Save", or press "Save all" once at the end.

A few tips:

- some entries (e.g. "Email") often don't need to be translated, in that case you still need to mark them as translated, otherwise Transifex won't be sure what to do with them; the easiest way is to click the "Copy source string" button in the top right (an icon that looks like two documents)
- the entries in the "Localizable" file (the biggest one) include some comments in the "Developer note" below the translation area which should explain in what context the text will be used
- sometimes, when the text is similar to one previously translated, there will be some suggestions listed at the bottom of the page that can help you translate the current entry
- the translation doesn't always need to be literal, just use common sense - keep the meaning and make it sound natural in your language, but it's ok if you drop some words or add new ones, or invert the order of sentences, etc.
- make sure you keep the original punctuation, e.g. if there's a colon or a period at the end of the original text, keep it in the translated text (unless it really makes more sense to do it differently)

### Submitting translation via GitHub

If you prefer to send us a translation as a pull request, you can do that too, just make sure you use the right language code (for new translations), use a proper encoding (UTF-8) and don't mess up the files somehow. The .strings files to be translated are in `Hive/xx.lproj` and `Hive/Controllers/xx.lproj`, where xx is your language code. Do NOT translate the .xib files - we will generate them automatically from the .strings files. (Although we'd really recommend giving Transifex a try, we use it ourselves too and it's really more convenient.)

### Testing

One you update a translation, we usually pull it into the code at most a few days later, and it should almost always be included in the next public release. Please test it then and check if everything looks OK - it happens sometimes that some phrases are much longer (or shorter) in some languages than in English and they don't fit in the designated place, or that the changed order of fields makes things look funny, etc. Especially right-to-left languages can cause problems. If you notice anything that doesn't look right, let us know (macsupport@hivewallet.com).

### Credits

We try to list all translators in the box in the "About Hive" dialog, but it's sometimes hard to figure out who's who and who translated what. So if you've submitted a translation and you aren't included there, and you'd like to be, let us know (and tell us what name exactly we should put there).
