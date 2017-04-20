```plaintext
You can customize language by giving new `weeks`, `monthLong`, `months`.
```

### Basic

If your language follows below condition,

You can customize to follow `basic` guideline.

```plaintext
1. Your language starts from Sunday.
2. Your language's format are 'YYYY-MM-DD', (2017-01-01)
3. You use multiple calendar that support multiple languages.
```

Follow this code. We are already fill up sample language (English).

```javascript
$('.calendar').pignoseCalendar({
    weeks: [
        'Sun',
        'Mon',
        'Tue',
        'Wed',
        'Thu',
        'Fri',
        'Sat'
    ],
    monthLong: [
        'January',
        'February',
        'March',
        'April',
        'May',
        'Jun',
        'July',
        'August',
        'September',
        'October',
        'November',
        'December'
    ],
    months: [
        'Jan',
        'Feb',
        'Mar',
        'Apr',
        'May',
        'Jun',
        'Jul',
        'Aug',
        'Sep',
        'Oct',
        'Nov',
        'Dec'
    ]
});
```