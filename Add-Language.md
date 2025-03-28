# Add Language
1) To add a new language.
2)  go to :
    -  `src/components/App/App.constants.js`.
3)  Add the new language to the `APP_LANGS` array with iso code ISO 639-1 language code.

4)  go to :
    -  `src/components/Settings/Language/Language.messages.js`.
5)  Add the new language following the snippet code:
```js
/* two letter language code
code:`en`
LanguageName: english
LanguageName1: English
*/

code: {
    id: 'cboard.components.Settings.Language.LanguageName',
    defaultMessage: 'LanguageName1'
  },
``` 
6)  go to :
src/translations/src/cboard.json
7)  add this line: `"cboard.components.Settings.Language.LanguageName": "LanguageName1"`.
8) open the command tool and write :`node ./scripts/crowdin-fetch-latest.js`

