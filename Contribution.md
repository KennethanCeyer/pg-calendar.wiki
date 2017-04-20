```plaintext
You can join in contribution!
We need many supports.
```

# Environment

Our library use those environment.

- RequireJS and Almond
- Grunt
- Moment
- jQuery

We must support.

- Browsers (IE9+, Chrome, Firefox, MAC Safari)
- Webpack bundling.

# I18N

  - If PIGNOSE-Calendar doesn't provide your language.
  - Please make new issue at [here](https://github.com/KennethanCeyer/PIGNOSE-Calendar/issues).
  - And please fill-up the form.

```javascript
### This is language request form.

- What is the language that you use?: (example: english)
- What is these language code?: (example: en)
- Please fill-up the languages to follow the format:
// date format follows moment sheet.
// Check below link.
// https://momentjs.com/docs/#/parsing/string-format/
format: 'YYYY-MM-DD',
// Starting day of week. (0 is Sunday[default], 6 is Saturday
// and all day of week is in consecutive order.
// In this example, We will start from Saturday.
week: 6,
// Weeks sun ~ sat.
weeks: [
    '',
    '',
    '',
    '',
    '',
    '',
    ''
],
// Month long names January ~ December
monthsLong: [
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    ''
],
// Month short names Jan ~ Dec
months: [
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    '',
    ''
]
```