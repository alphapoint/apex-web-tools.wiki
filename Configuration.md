Configuration can be adjusted for your site by updating `local/config.js`. This file will override any default configuration values in the main APEX Web configuration.

Each main heading is a property in the configuration file, while each sub heading represents a property that would contain a setting. See examples below.

# global

```javascript
{
  "global": {
    "template": "MILAN",
    "siteName": "AlphaPoint",
    "gateway": "wss://api_demo.alphapoint.com/WSGateway/",
    "theme": "dark",
    "locale": "en-US",
    "dateFormat": "M/D/YYYY",
    "timeFormat": "HH:mm:ss",
    "dateTimeFormat": "M-D-YYYY h:mma"
  }
}
```

## template

_string_. Valid values are as follows: 

- `NEWYORK`: Advanced trading interface with a robust settings and KYC interface
- `MILAN`: Retail-oriented cryptocurrency buy, sell, and wallet interface. Also includes the `NEWYORK` trading interface.
- `CAPETOWN`: Up-front KYC workflow that otherwise includes all the features of `MILAN`.

## siteName
_string_. Used in the page footer and in the Google Authenticator app.

## gateway
_string_. URL of the APEX gateway, provided by AlphaPoint. May be dynamically changed during deployment process.

## theme
_string_. Changes the base color scheme of the interface. Choices are `dark` and `light`.

## locale
_string_. Valid values are BCP 47 language tags e.g. `"en-US"`, `"pt-BR"`

## dateFormat
_string_. Formats supported are any ordering of `M`/`MM`, `D`/`DD` and `YYYY` with `-`, `/`, or `.` separators.

## timeFormat
_string_. Time display format based on the [date-fns format tokens](https://date-fns.org/v1.29.0/docs/format).

## dateTimeFormat
_string_. A combination of the above, e.g. `MM/DD/YYYY HH:mm`.

## Products
_array of strings_. Contains an array of products that are going to be used in the app, e.g. `["BTC", "ETH", "LTC", "USD"]`. If set, products not included on this list will effectively be ignored. Otherwise, all products will be shown in the order they were entered.

## Instruments
_array of strings_. Same as products but for instruments, e.g. `["BTCUSD", "ETHUSD", "LTCBTC"]`. Again, if this option is set, any instruments not included on this list will be ignored. Otherwise, all instruments will be shown in the order they were entered.

# BalancesLayout
```javascript
{
  "BalancesLayout": {
    "usePagination": true,
    "maxLines": 100
  }
}
```

## usePagination
_boolean_. Used to control whether or not to show pagination controls.

## maxLines
_boolean_. Maximum results shown in balances activity.

# Deposit
```javascript
{
  "Deposit": {
    "generateNewKey": true,
    "BankName": "My Bank",
    "BankWireNumber": "1234567890",
    "BankAccountNumber": "123456"
  }
}
```
## generateNewKey
_boolean_. If set to `true`, a new deposit address will be provided to the user each time they open the deposit interface (recommended). Otherwise, only one deposit address will be provided to the user.

## BankName
_string_. Displayed during fiat deposits. 

## BankWireNumber
_string_. Displayed during fiat deposits. 

## BanAccountNumber
_string_. Displayed during fiat deposits. 

# KYC
Has two properties, type and levels

## type
_string_. KYC type. Valid options are `IM` (Identity Mind) and `Manual`.

## levels 
_array of objects_. The different levels available for the current kyc type each level will have information such us:

* `label` - Text to be displayed that will work as the level name
* `description`
* `verifiedMessage`: the text to display when that level has been verified
* `underReviewMessage`: text to display when this level is under review
* `sections`: The sections array holds this level form for applying for the next level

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

# Pagination

## maxPages
_integer_. Number of page numbers listed at the center of the common pagination component.

Default:
```javascript
{
  "Pagination": {
    "maxPages": 5
  }
}
```

# RecentActivity

## showTransfers
_boolean_. Determines whether in-exchange transfers ("Send to a Friend") should be shown in the Recent Activity feed.

Default:
```javascript
{
  RecentActivity: {
    showTransfers: false
  }
}
```

# RetailBuySell

## dealPrices
_object of arrays of integers_. For templates that include a buy/sell layout (currently `MILAN` and `CAPETOWN`). An object, where each key is an instrument, and the value is an array of integers representing the prices displayed on the buy/sell interface.

Default:
```javascript
{
  "RetailBuySell": {
    "dealPrices": {
      "BTCUSD": [100, 200, 500, 1000],
      "ETHUSD": [100, 200, 500, 1000],
      "LTCUSD": [100, 200, 500, 1000],
      "BCHUSD": [100, 200, 500, 1000],
      "LTCBTC": [0.1, 0.5, 1, 2]
    }
  }
}

# SignupForm

## useEmailAsUsername
_boolean_. Allows the User to use the email as it's username, this configuration option is also used in the *"Problem Logging In"* modal since this will tell if the app should expect an email as the input or not

Default:
```javascript
{
  SignupForm: {
    useEmailAsUsername: false
  }
}
```

## AdditionalFields
_array_. Collect additional information on the signup form which will be saved along with the rest of the user's profile once signup is complete.

```javascript
    [{
        "label": "First Name",
        "name": "firstName",
        "type": "text",
        "validators": ["required"]
    }]
```

# TradingLayout

## usePagination
_boolean_. Determines whether pagination is used on the trading page.

Default:
```javascript
{
  TradingLayout: {
    usePagination: true
  }
}
```

## maxLines
_integer_. Number of lines to show before pagination.

# TVChart

These are settings passed along to TradingView. The properties listed here are common customizations, but there are many more documented in the (TradingView Charting Library Wiki)[https://github.com/tradingview/charting_library/wiki] (requires (special access)[https://www.tradingview.com/HTML5-stock-forex-bitcoin-charting-library/]).

## disabled_features

_array_. List of default features that will be turned off when the chart loads.

Default:
```javascript
 "TVChart": {
    "timezone": "America/New_York",
    "locale": "en",
    "disabled_features": [
      "header_widget",
      "timeframes_toolbar",
      "control_bar",
      "edit_buttons_in_legend",
      "context_menus",
      "left_toolbar",
      "header_symbol_search",
      "header_compare",
      "header_fullscreen_button",
      "use_localstorage_for_settings",
      "save_chart_properties_to_local_storage"
    ]
  }
```

## library_path
_string_. Path to your copy of the TradingView charting library, relative to the web root.

Default:
```javascript
{
  TVChart: {
    library_path: '/vendor/tradingView/'
  }
}
```

## locale

_string_. Language code used for localizations.

Default:
```javascript
{
  TVChart: {
    locale: "en"
  }
}
```

## timezone

_string_. Timezone used when displaying date/time information on the various axes. 

Default:
```javascript
{
  TVChart: {
    timezone: "America/New_York"
  }
}
```