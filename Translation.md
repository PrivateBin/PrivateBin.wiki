As of ZeroBin 0.21 translations are available and PrivateBin is no longer English only.

The translation concept follows similar concepts as GNU gettext:
- Each language has a translation file containing all its translated texts.
- As the message IDs we use the sentences in English. Therefore any untranslated messages will fall back to English and no English translation files need to be added.
- Plural forms are supported.

## TL;DR: How to translate

**You can use the webinterface provided at [Crowdin](https://crowdin.com/project/privatebin).** The changes will be synched back into a branch in this project and a merge request will be raised for review.

If you prefer to use a text editor and git, follow this process:

1. Go into the directory [`i18n`](https://github.com/PrivateBin/PrivateBin/tree/master/i18n).
2. Copy `en.json` into your languages [two-letter ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes#Partial_ISO_639_table), i.e. to `jp.json` for a Japanese translation.
3. Open the file in a text editor and change the messages after the English message ID.
4. Save the file in UTF-8 character encoding.
5. Add your new language code into the array called `supportedLanguages` in `js/privatebin.js` (around line 420).
6. (optional) Since you modified the JavaScript file you have to update [the SRI hashes too](Development#subresource-integrity-for-javascript-resources). If you do not manage this, you may also just leave this task to the maintainers, who can do this for you when merging the PR in step 8.
7. (depending on the language) By default it is assumed a language has a single plural form with anything except one being a plural (i.e. "0 day**s**", "2 day**s**", but "1 day". Many languages have more complex plural rules and/or more then one plural forms. You can [look up the rules](http://localization-guide.readthedocs.org/en/latest/l10n/pluralforms.html) for your language and if necessary add an exception with that formula to both the `I18n.getPluralForm()` method in `js/privatebin.js` (around line 570) and the `\PrivateBin\I18n\_getPluralForm()` method in `lib/I18n.php` (around line 300).
8. Done. Now you can create a pull requests to get your translation merged into the official PrivateBin.

## Technical Details

### Format

As PrivateBin has to provide a logic for both the server and the client side, the format of choice is JSON. You find these files in the directory `i18n`; They have to be accessible through the webserver.

Each translation file is saved under the name of the languages two-letter ISO code and contains one JSON object. The attributes of the object are the message IDs to be translated from English and the values stored in them are the translated strings.

### Dynamic values

Often a dynamic value should be inserted into the message. In these cases the message IDs will be ideally full sentences, as the position of these values might change in different languages. The dynamic values are marked by either `%s` for strings or `%d` for numbers in the message ID.

### Plural forms

Many languages use plural forms and some even more then one. For number dependent messages, an array of strings instead of a string can be set in the value of an attribute. Each language has a rule to decide which element from the array to use, given a certain number. Most languages will have the singular in the first position and the plural in the second. Here is an example for French:

    {
    [...]
        "%d seconds": ["%d seconde", "%d secondes"],
    [...]
    }

Some languages can have more then one plural forms. Which form to use, depending on a given number, is [decided based on a formula](http://localization-guide.readthedocs.org/en/latest/l10n/pluralforms.html).

Due to the way the Crowdin webinterface works, you will find multiple plural cases in all translations. In languages that don't use the additional ones, they can be left untranslated or replaced with one of the existing plural cases. These translations well be marked with a bracket explaining which case is intended for context, i.e. `(singular)`, `(1st plural)` - Please remove these brackets in the translated string.

### Gotchas

Currently we do not inform the JS part about the available languages on the server, but instead these are statically encoded in the file `js/privatebin.js` in the property `i18n.supportedLanguages` (around line 300). If you add a new language, remember to add it there, too.

If your new language does use more complex plurals then English, you need to add the [formula](http://localization-guide.readthedocs.org/en/latest/l10n/pluralforms.html) for it in two places:
* [lib/I18n.php](https://github.com/PrivateBin/PrivateBin/blob/master/lib/I18n.php) in class i18n, method _getPluralForm()
* [js/privatebin.js](https://github.com/PrivateBin/PrivateBin/blob/master/js/privatebin.js) in class i18n, method getPluralForm()

For the language labels displayed in the optional language selection drop down menu, a file called `i18n/languages.json` was created. Most languages should already be included with a translated language label and its English translation.

If you provide translations for one of the languages not included in the list, you need to add it in there. Create a new property with a (not yet existing) ISO code and the language labels in its native form and translated to English, as in the example below:

    {
    [...]
        "qp": ["tlhIngan Hol", "Klingon"],
        "13": ["1337 5934|<", "Leetspeak"],
    [...]
    }
