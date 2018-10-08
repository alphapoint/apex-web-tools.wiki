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
- **phone** (includes international number formats)

# options
*object* Object where keys represent the internal values and the values represent the values the user sees. Only needed for the **select** field type.
