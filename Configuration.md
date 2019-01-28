Configuration can be adjusted for your site by updating `local/config.js`. This file allow you to adjust behavior of the APEX Web app to meet your needs.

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
    "dateTimeFormat": "M-D-YYYY h:mma",
    "authTimeout": 0,
    "phoneWhiteListCountries": ["US", "GB", "FR", "CA"],
    "siteLogo": "site-logo.svg"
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
This setting allows for decimal places to be split according to `.` or `,` 

## dateFormat
_string_. Formats supported are any ordering of `M`/`MM`, `D`/`DD` and `YYYY` with `-`, `/`, or `.` separators.

## timeFormat
_string_. Time display format based on the [date-fns format tokens](https://date-fns.org/v1.29.0/docs/format).

## dateTimeFormat
_string_. A combination of the above, e.g. `MM/DD/YYYY HH:mm`.

## products
_array of strings_. Contains an array of products that are going to be used in the app, e.g. `["BTC", "ETH", "LTC", "USD"]`. If set, products not included on this list will effectively be ignored. Otherwise, all products will be shown in the order they were entered.

## instruments
_array of strings_. Same as products but for instruments, e.g. `["BTCUSD", "ETHUSD", "LTCBTC"]`. Again, if this option is set, any instruments not included on this list will be ignored. Otherwise, all instruments will be shown in the order they were entered.

## authTimeout
_integer_. When an attempt to revalidate a user’s authentication token takes longer than `authTimeout` ms, the token is deleted and the browser reloads, effectively logging out the user. This functionality is turned off by default. 

## phoneWhiteListCountries
_array of strings_. A list of country codes to include on all phone inputs. [This is a list of the available country codes](https://github.com/catamphetamine/react-phone-number-input/blob/master/locale/default.json), but you should only include the keys, and not the labels, so that the option should look like `["US", "GB", "FR", "CA"]`.

## siteLogo
_string_. Used to override the default site logo utilized in the app. Logos should be located in ./local/logos. The site logo utilized on the landing-page is changeable via adjusting your index.html.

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
    "MinimumVerificationLevel": 0,
    "generateNewKey": true,
    "showDepositIdModal": false
  }
}
```
## MinimumVerificationLevel
_integer_. The minimum verification level a user account must have in order to deposit.

## generateNewKey
_boolean_. If set to `true`, a new deposit address will be provided to the user each time they open the deposit interface (recommended). Otherwise, only one deposit address will be provided to the user.

## showDepositIdModal
_boolean_. If set to `true`, a modal will appear after a deposit is completed showing the deposit ticket ID with a short confirmation message.

## [Currency-Specific Deposit Configuration]

```javascript
{
  Deposit: {
    USD: {
      "instructions": {
        "text": ["To deposit USD to your account, please see the instructions here:"],
        "link": {
          "url": "https://chase.com/",
          "text": "How to deposit USD to my account via bank transfer"
        }
      },
      "bankName": "My USD Bank",
      "bankWireNumber": "1234567890",
      "bankAccountNumber": "123456"
    }
  }
}
```

### instructions
_object_. Will override the deposit instructions that appear to the left of the deposit form and also allow for the inclusion of a link. The object must have the following properties:

- `text` an array of strings which render as a series of paragraphs
- `link` an object with the property of `url` and `text` which will be used to render the link

### bankName
_string_. Displayed during fiat deposits. 

### bankWireNumber
_string_. Displayed during fiat deposits. 

### bankAccountNumber
_string_. Displayed during fiat deposits.


# Footer

```javascript
{
  Footer: {
    links: [
      [
        {
          text: "Terms & Conditions",
          link: ""
        },
        {
          text: "Privacy Policy",
          link: ""
        }
      ],
      [
        {
          text: "info@alphapoint.com",
          link: "mailto:info@alphapoint.com"
        },
        {
          text: "www.alphapoint.com",
          link: "https://www.alphapoint.com"
        }
      ]
    ]
  }
}
```

## links
_arrays of arrays of objects of strings_. A list of links to show in the footer. These links can be translated.

# InstrumentSelector

```javascript
  "InstrumentSelector": {
    "instruments": []
  },
```

## instruments
_array of strings_. A list of instruments that should be included on the instrument selector (and therefore the dashboard/exchange/trade screens).

# KYC
The know your customer (KYC) workflows within the APEX platform are varied depending on the platform, and should not be adjusted without consulting with an expert at AlphaPoint.

## UpfrontKYC
_boolean_. Used to gate the entire app until KYC reaches MinimumVerificationLevel's level.

## MinimumVerificationLevel
_integer_. The minimum verification level a user account must have in order to trade on the exchange.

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

A section holds metadata for creating a form as well as a label for identifying the section visually. See [Field API](https://github.com/alphapoint/apex-web-tools/wiki/Field-API) documentation.

# Pagination
```javascript
{
  "Pagination": {
    "maxPages": 5
  },
}
```
## maxPages
_integer_. Number of page numbers listed at the center of the common pagination component.

# RecentActivity
```javascript
{
  RecentActivity: {
    showTransfers: false
  }
}
```
## showTransfers
_boolean_. Determines whether in-exchange transfers ("Send to a Friend") should be shown in the Recent Activity feed.


# RetailBuySell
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
```

## dealPrices
_object of arrays of integers_. For templates that include a buy/sell layout (currently `MILAN` and `CAPETOWN`). An object, where each key is an instrument, and the value is an array of integers representing the prices displayed on the buy/sell interface.

# Settings

```javascript
{
  Settings: {
    affiliate: true,
    apiKeys: true,
    kyc: true,
    loyaltyToken: true,
    tradeReports: true,
    userContacts: true
  },
}
```

## affiliate

_boolean_. Toggles display of the Affiliate Program section of the settings menu.

## apiKeys

_boolean_. Toggles display of the API Keys section of the settings menu.

## kyc

_boolean_. Toggles display of the Verification Level section of the settings menu.

## loyaltyToken

_boolean_. Toggles display of the Loyalty Token section of the settings menu.

## tradeReports

_boolean_. Toggles display of the Trade Reports section of the settings menu.

## userContacts

_boolean_. Toggles display of the User Contacts section of the settings menu.

# SignupForm

```javascript
{
  "SignupForm": {
    "useEmailAsUsername": false,
    "additionalFields": [],
    "privacyPolicyLink": "/",
    "termsAndServicesLink": "/"
  },
}
```

## useEmailAsUsername
_boolean_. Signup forms will no longer include a user name field, and use the email instead. This configuration option is also used in the *"Problem Logging In"* modal, where an already-entered username can be used as an email.

## additionalFields
_array of objects_. Collect additional information on the signup form which will be saved along with the rest of the user's profile once signup is complete. A field could look like this:

```javascript
    [{
        "label": "First Name",
        "name": "firstName",
        "type": "text",
        "validators": ["required"]
    }]
```

## privacyPolicyLink

The link to the privacy policy that is linked from the signup confirmation message.

## termsAndServicesLink

The link to the terms of service that is linked from the signup confirmation message.

# TradingLayout
```javascript
{
  TradingLayout: {
    chart: 'TradingView',
    usePagination: true,
    maxLines: 6
  }
}
```
## chart
_string_. Choose which charting library to use from the following options:

- `APEX`: a high-performance but streamlined chart library that uses no external dependencies
- `TradingView`: the industry standard in price charting, with a huge number of features and options

## usePagination
_boolean_. Determines whether pagination is used on the trading page.

## maxLines
_integer_. Number of lines to show before pagination.

# TradingView

These are settings passed along to TradingView. The properties listed here are common customizations, but there are many more documented in the [TradingView Charting Library Wiki](https://github.com/tradingview/charting_library/wiki) (requires [special access](https://www.tradingview.com/HTML5-stock-forex-bitcoin-charting-library/)).
```javascript
{
  "TradingView": {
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
}
```

## custom_css_url
_string_. Path to a css file that can be injected into the TradingView wrapper.

## disabled_features
_array_. List of [featuresets](http://tradingview.github.io/featuresets.html) that will be turned off when the chart loads.

## library_path
_string_. Path to your copy of the TradingView charting library, relative to the web root.

## locale
_string_. Language code used for localizations.

## timezone
_string_. Timezone used when displaying date/time information on the various axes. 


# Withdraw

```javascript
  "Withdraw": {
    "MinimumVerificationLevel": 0
  },
```

## MinimumVerificationLevel
_integer_. The minimum verification level a user account must have in order to withdraw.


# LandingPage
```javascript
{
  "LandingPage": {
    "forceLogIn": false
  },
}
```

## forceLogIn
_boolean_. Used to control whether or not to show login in place of landing-page.
