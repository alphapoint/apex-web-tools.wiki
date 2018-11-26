A field should look like this:

```javascript
{
  "label": "Billing Country",
  "name": "country",
  "type": "select",
  "options": {
    "AF": "Afghanistan",
    "AX": "Åland Islands"
  }
}
```

# label
*string* The label of the field to be displayed to the user.

# name
*string* The internal name of the field, which may be important for KYC forms.

# type
*string* Valid types include:

- **text**
- **email** (includes email validation)
- **number** (includes number validation)
- **select** (MUST include options, explained below)
- **date** (includes date validation)
- **phone** (includes international number formats, countries accepted can be filtered -application wide- by using the _global.phoneWhiteListCountries_)
- **image** (Upload field that accepts only _jpg, jpeg, png, gif_ formats)
- **document** (Upload field that accepts only _doc, docx, pdf_ formats)
- **country** (A select field populated with the _Countries_ prop on the config to avoid repetition, countries can be filtered on a per field basis using either _whiteList_ or _blackList_ properties )
- **upload** (Allows to upload any type of files, can filter with _acceptedFiles_ prop)

# options
*object* Object where keys represent the internal values and the values represent the values the user sees. Only needed for the **select** field type.

# validations
*string* Validation names include:
- **required** 
- **email**
- **alphanumeric** (Numbers & letters)
- **isDate**,
- **maxLength**,
- **isValidPhone** (This should be used for validating phone numbers not maxLength since the phone numbers are formatted making difficult to know the amount of characters on the field),
- **numeric**