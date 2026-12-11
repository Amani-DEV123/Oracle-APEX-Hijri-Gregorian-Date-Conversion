
# Hijri & Gregorian Date Conversion (Oracle APEX)

Hijri and Gregorian Date Conversion built with Oracle APEX and JavaScript using the Umm al-Qura calendar. The solution enables automatic bidirectional date conversion between Hijri and Gregorian calendars, provides an interactive Arabic Hijri date picker, and integrates with Aladhan API to verify conversion results against the Umm al-Qura calendar method (UAQ).

---

## Features

- Convert Hijri dates to Gregorian dates automatically.
- Convert Gregorian dates to Hijri dates automatically.
- Support the Umm al-Qura calendar system.
- Provide an interactive Hijri date picker in Arabic.
- Automatically synchronize both date fields.
- Perform date conversion directly in the browser using JavaScript.
- Use Julian Day (JD) for conversion between calendar systems.
- Integrate with Aladhan API for external date verification.
- Compare local conversion results with API results.
- Display a warning when a date mismatch is detected.
- Handle API failures without interrupting the local conversion process.

---

## Main Components

### Calendar Initialization

Initialize the Umm al-Qura and Gregorian calendar instances using the jQuery Calendars library.

```javascript
var ummalqura = $.calendars.instance('ummalqura');
var gregorian = $.calendars.instance('gregorian');
```

### Gregorian to Hijri Conversion

The `gregToHijri()` function converts a Gregorian date into its corresponding Hijri date using the Umm al-Qura calendar.

```javascript
function gregToHijri(isoDate) {
  var p = isoDate.split('-');

  var g = gregorian.newDate(
    +p[0], +p[1], +p[2]
  );

  return ummalqura.fromJD(g.toJD())
                  .formatDate('dd-mm-yyyy');
}
```

### Hijri to Gregorian Conversion

The `hijriToGreg()` function converts a Hijri date into its corresponding Gregorian date.

```javascript
function hijriToGreg(hijriDate) {
  var p = hijriDate.replace(/\//g, '-').split('-');

  var h = ummalqura.newDate(
    +p[2], +p[1], +p[0]
  );

  return gregorian.fromJD(h.toJD())
                  .formatDate('yyyy-mm-dd');
}
```

Both conversion functions use Julian Day (JD) as an intermediate representation to convert dates between the two calendar systems.

### Hijri Date Picker

Configure an interactive Arabic Hijri date picker using jQuery Calendars Picker.

```javascript
$('#P15_HIJRI_DATE').calendarsPicker(
  $.extend(
    {},
    $.calendarsPicker.regionalOptions['ar'],
    {
      calendar: $.calendars.instance('ummalqura', 'ar'),
      dateFormat: 'dd-mm-yyyy',
      alignment: 'bottomLeft',

      prevText: '‹',
      nextText: '›',

      onSelect: function () {
        $('#P15_HIJRI_DATE').trigger('change');
      }
    }
  )
);
```

The date picker provides:

- Arabic calendar localization.
- Umm al-Qura date selection.
- Customized navigation controls.
- Automatic change event triggering after date selection.

### Automatic Date Synchronization

Oracle APEX Dynamic Actions handle automatic synchronization between the Hijri and Gregorian date fields.

**Gregorian Date Change**

```javascript
var g = $v('P15_GREG_DATE');

if (g) {
  var h = gregToHijri(g);

  if ($v('P15_HIJRI_DATE') !== h) {
    $s('P15_HIJRI_DATE', h, null, true);
  }

  verifyWithApi();
}
```

**Hijri Date Change**

```javascript
var h = $v('P15_HIJRI_DATE');

if (h) {
  var g = hijriToGreg(h);

  if ($v('P15_GREG_DATE') !== g) {
    $s('P15_GREG_DATE', g, null, true);
  }

  verifyWithApi();
}
```

Each Dynamic Action updates the corresponding date field automatically whenever the user changes either date.

### API Verification

Integrate with Aladhan API using JavaScript `fetch()` to verify the locally calculated Hijri date.

```javascript
function verifyWithApi() {

  var greg = $v('P15_GREG_DATE');
  var hijri = $v('P15_HIJRI_DATE');

  if (!greg || !hijri) return;

  var p = greg.split('-');

  fetch(
    'https://api.aladhan.com/v1/gToH/' +
    p[2] + '-' + p[1] + '-' + p[0] +
    '?calendarMethod=UAQ'
  )
  .then(function (r) {
    return r.json();
  })
  .then(function (data) {

    if (data.code !== 200 || !data.data.hijri) return;

    var h = data.data.hijri;

    var apiHijri =
      h.day.padStart(2, '0') + '-' +
      String(h.month.number).padStart(2, '0') + '-' +
      h.year;

    if (apiHijri !== hijri) {

      console.warn(
        'Hijri mismatch. Library:',
        hijri,
        'API:',
        apiHijri
      );

      apex.message.showErrors([{
        type: 'warning',
        location: 'inline',
        pageItem: 'P15_HIJRI_DATE',
        message:
          'Warning: API verification returned a different Hijri date (' +
          apiHijri + ').',
        unsafe: false
      }]);

    } else {
      apex.message.clearErrors();
    }

  })
  .catch(function (e) {
    console.warn('API check skipped:', e);
  });
}
```

**Verification Logic**

- Send the Gregorian date to Aladhan API.
- Retrieve the corresponding Hijri date using the UAQ calendar method.
- Compare the API result with the local JavaScript conversion.
- Display an inline warning when the results differ.
- Keep the local conversion independent of API availability.

API verification is an additional validation layer and does not modify either date field.

---

## API Reference

**Aladhan API**

https://api.aladhan.com/

The project uses the Gregorian-to-Hijri endpoint:

```text
/v1/gToH/{date}?calendarMethod=UAQ
```

The `UAQ` parameter specifies the Umm al-Qura calendar method.

---

## Technologies

- Oracle APEX
- Oracle Database
- JavaScript
- jQuery
- jQuery Calendars Library
- jQuery Calendars Picker
- Umm al-Qura Calendar
- REST API
- Fetch API
- HTML
- CSS

---

## JavaScript Libraries

The project uses the following JavaScript library components:

- jQuery Calendars Core
- jQuery Calendars Plus
- jQuery Calendars Umm al-Qura
- jQuery Calendars Picker

These libraries provide calendar initialization, date calculations, Umm al-Qura support, and the interactive date picker.

---
## Demo

![Demo 1](NameDateConversion.gif)

---

## Highlights

- Bidirectional Hijri and Gregorian date conversion.
- Umm al-Qura calendar support.
- Arabic interactive Hijri date picker.
- Instant client-side date conversion.
- Julian Day-based calendar conversion.
- REST API integration for external verification.
- Automatic synchronization using Oracle APEX Dynamic Actions.
- Separation between local conversion and API verification.
- Mismatch detection and user notifications.
- Reduced dependency on external API availability for date conversion.

---

## Purpose

This project demonstrates how JavaScript libraries and REST APIs can be integrated into Oracle APEX to build practical calendar functionality, automate date conversion, and provide an additional verification mechanism using an external API.
