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

### Forking Hive

To edit the .strings files, make your own fork of the [grabhive/hive-osx](https://github.com/grabhive/hive-osx) repo on GitHub. Push your changes to the fork, and when you're finished, send us a pull request.

### Translating .strings files

The .strings files to be translated are in `Hive/xx.lproj` and `Hive/Controllers/xx.lproj`, where xx is your language code. They should be encoded in UTF-8, if they're not, then something went wrong. You should be able to open them in any text editor, or in Xcode if you have it installed.

When translating the view controller strings files (in `Controllers`), you don't need to translate every single entry - there are some labels listed there that just don't appear in the UI at all. I don't have any good ideas how to hide those. If you see an entry named like a type of a control like "Label", "Text Cell" etc., or one that looks like a placeholder string (e.g. "John Whatshisface") then just skip it because it won't be used anyway. (`Localizable.strings` doesn't have this problem - all the entries there are needed.)

Do not translate the .xib files - we will generate them automatically from the .strings files ([as explained above](https://github.com/grabhive/hive-osx/wiki/I18n-guide#updating-the-translated-xib-files)).

### Testing

If you want to test the translations after you make a change, you'll need to have all the developer tools installed. Install latest Xcode (5.0+) and then follow the [README](https://github.com/grabhive/hive-osx) to install everything that Hive requires (if you can't make it work and you think something is missing in the installation instructions, please tell us!).

When everything is installed, you should be able to build and run the project using the "play" button or by pressing Cmd+R. Any changes you make to `Localizable.strings` should be visible immediately after rebuilding the project. To switch languages, go to "Languages & Text" in the system preferences and reorder the languages on the list (you need to close and restart Hive after switching to a different language).

Testing changes to the .strings files in `Controllers` is a bit more tricky. Xcode doesn't actually use them directly, it uses the XIB files which you need to rebuild from the original XIB file and the translated .strings file. See the "[Updating the translated XIB files](https://github.com/grabhive/hive-osx/wiki/I18n-guide#updating-the-translated-xib-files)" section above to read how to do that. If after updating the XIB files and rebuilding the project you still don't see your changes, try cleaning the build files (Product->Clean) and building the project again.

If you test the app with the strings you've translated, you might find places where something is not displaying properly. In a lot of cases, the translated label will be longer than the English label and the UI control might not be big enough to fit the longer text. If you notice anything like that, it will have to be changed in the original XIB or in the ObjC code - please let us know and we'll look into it.