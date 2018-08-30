Configuration can be adjusted for your site by updating `local/config.js`. This file will override any default configuration values in the main APEX Web configuration.

Each main heading is a property in the configuration file, while each sub heading represents a property that would contain a setting. See examples below.

# global

## template

_string_. Valid values are as follows: 

- `"NEWYORK"` - Advanced trading interface with a robust settings and KYC interface
- `"MILAN"` - Retail-oriented cryptocurrency buy, sell, and wallet interface. Includes the `NEWYORK` trading interface.
- `"CAPETOWN"` - Up-front KYC workflow that otherwise includes all the features of `MILAN`.

Default:
```javascript
{
  global: {
    template: 'NEWYORK'
  }
}
```

## siteName
_string_. Used in the page footer and in the Google Authenticator app.

Default:
```javascript
{
  global: {
    siteName: 'My Cool Exchange'
  }
}
```

## gateway

_string_. URL of the APEX gateway, provided by AlphaPoint. May be dynamically changed during deployment process.

## locale
_string_. Valid values are BCP 47 language tags e.g. `"en-US"`, `"pt-BR"`

## dateFormat
_string_. Formats supported are any ordering of M/MM, D/DD and YYYY with -, /, or . separators.

## timeFormat
_string_. Time display format based on the [date-fns format tokens](https://date-fns.org/v1.29.0/docs/format) e.g. `HH:mm:ss`.

## dateTimeFormat
_string_. A combination of the above, e.g. `MM/DD/YYYY HH:mm`.

## Products
_array of strings_. Contains an array of products that are going to be used in the app, e.g. `["BTC", "ETH", "LTC", "USD"]`. If set, products not included on this list will effectively be ignored. Otherwise, all products will be shown in the order they were entered.

## Instruments
_array of strings_. Same as products but for instruments, e.g. `["BTCUSD", "ETHUSD", "LTCBTC"]`. Again, if this option is set, any instruments not included on this list will be ignored. Otherwise, all instruments will be shown in the order they were entered.

# Deposit

## generateNewKey
_boolean_. If set to `true`, a new deposit address will be provided to the user each time they open the deposit interface (recommended). Otherwise, only one deposit address will be provided to the user.

## BankName
_string_. Displayed during fiat deposits. 

## BankWireNumber
_string_. Displayed during fiat deposits. 

## BanAccountNumber
_string_. Displayed during fiat deposits. 

# BalancesLayout

## usePagination
_boolean_. Used to control whether or not to show pagination controls.

## maxLines
_boolean_. Maximum results shown in balances activity.

# KYC
Has two properties, type and levels

## type: *string*
KYC type

## levels: *array* 
The different levels available for the current kyc type each level will have information such us:

* label: Text to be displayed that will work as the level name
* description
* verifiedMessage: the text to display when that level has been verified
* underReviewMessage: text to display when this level is under review
* sections: The sections array holds this level form for applying for the next level

### levels.sections

A section holds metadata for creating a form as well as a label for identifying the section visually. 
A form field looks like this:
```
    {
        "label": "First Name",
        "name": "firstName",
        "type": "text",
        "validators": ["required"]
    }
```

# RecentActivity

## showTransfers
_boolean_

# SignupForm
## useEmailAsUsername
_boolean_. Allows the User to use the email as it's username, this configuration option is also used in the *"Problem Logging In"* modal
since this will tell if the app should expect an email as the input or not

# OrderHistory
 * usePagination: *boolean*
 
 * maxLines: *integer*
