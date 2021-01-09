Configuration can be adjusted for your site by updating `local/config.js`. This file allow you to adjust behavior of the APEX Web app to meet your needs.

Each main heading is a property in the configuration file, while each sub heading represents a property that would contain a setting. See examples below.

***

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

***

# ApiKeys
```javascript
ApiKeys: { 
    documentationLink: "https://alphapoint.github.io/slate/"
}
```

## documentationLink
_string_. The link to the api documentation located within user-settings page. URL is labeled "View: API Documentation".

***

# BalancesLayout
```javascript
BalancesLayout: {
  usePagination: true,
  maxLines: 100
}
```

## usePagination
_boolean_. Used to control whether or not to show pagination controls.

## maxLines
_boolean_. Maximum results shown in balances activity.

***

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

***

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

***

# InstrumentSelector

```javascript
  "InstrumentSelector": {
    "instruments": []
  },
```

## instruments
_array of strings_. A list of instruments that should be included on the instrument selector (and therefore the dashboard/exchange/trade screens).

***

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

***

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

***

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

***

# RetailBuySell
```javascript
{
  "RetailBuySell": {
    "orderType": 2,
    "timeInForce": 4,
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

## orderType
_integer_. The order type to submit from the Retail Buy/Sell page. Corresponds to the same constants as "SendOrder" (https://alphapoint.github.io/slate/#sendorder). 

_Note: this configuration is deprecated in apex-web v0.5 and up, the Retail Buy/Sell page submits a "Market by Value" order._

## timeInForce
_integer_. The TimeInForce setting for orders submitted on the Retail Buy/Sell page. Corresponds to the same constants as "SendOrder" (https://alphapoint.github.io/slate/#sendorder). 

_Note: this configuration is deprecated in apex-web v0.5 and up, the Retail Buy/Sell page submits a "Market by Value" order._

## dealPrices
_object of arrays of integers_. For templates that include a buy/sell layout (currently `MILAN` and `CAPETOWN`). An object, where each key is an instrument, and the value is an array of integers representing the prices displayed on the buy/sell interface.

_Deal quantities are generated via movement on the exchange’s order book. Lack of quantities can happen when there isn't enough liquidity in the market to fulfill the order._

***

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

***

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

***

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

***

# TradingView

These are settings passed along to TradingView, an advanced financial visualization platform integrated with the Apex-Web codebase. None of the properties listed here are required unless intended to be utilized.
```javascript
TradingView: {
    custom_css_url: "public/vendor/tradingview/charting_library-dark-theme.css",
    disabled_features: [],
    enabled_features: [],
    library_path: "",
    locale: "en",
    timezone: "America/New_York",
    time_frames: []
}
```

## custom_css_url
_string_. Path to a css file that can be injected into the TradingView wrapper, relative to the web root.

## disabled_features
_array_. List of featuresets that will be disabled on when the chart loads if included in this array. By default these features are enabled.

Features Capable of disabling:

* header_widget: Toggles the visibility of the actionable items located at the top of the chart.
* timeframes_toolbar: Toggles time-frame list visibility located in the timeframes picker at the chart bottom-left.

## enabled_features
_array_. List of featuresets that will be turned on when the chart loads if included in this array.

By default these features are disabled.

Features Capable of enabling:

* header_screenshot: Allows a screenshot of the current chart to be taken. head_widget must also be enabled in order to see this functionality.
* header_undo_redo: Toggles the ability to show the undo and redo buttons, which allow you to step forwards and backwards through actions enacted on the chart. The head_widget must also be enabled in order to see this functionality.
* header_chart_type: Toggles the ability to switch the type of chart, located in the head_widget. Types Available: Bars, Candles, Hollow Candles, Heikin Ashi, Line, Area, and Baseline. The head_widget must also be enabled in order to see this functionality.
* left_toolbar: Toggles the ability to view the left toolbar, which contains chart drawing and annotation tools. **_Note: The Left Toolbar requires its container element to have a width of 566px+ and a height of 450px+ for visibility on screen._**

## library_path
_string_. Path to your copy of the TradingView charting library, relative to the web root.

## locale
_string_. Language code used for localizations.

Supported locale settings:

* Chinese = zh
* English = en
* French = fr
* German = de
* Hebrew = he_IL
* Italian = it
* Japanese = ja
* Korean = ko
* Polish = pl
* Portuguese = pt
* Russian = ru
* Spanish = es
* Thai = th
* Turkish = tr
* Vietnamese = vi

## timezone
_string_. Timezone used when displaying date/time information on the various axes. 

Supported time zones:

* "America/New_York"
* "America/Los_Angeles"
* "America/Chicago"
* "America/Phoenix"
* "America/Toronto"
* "America/Vancouver"
* "America/Argentina/Buenos_Aires"
* "America/El_Salvador"
* "America/Sao_Paulo"
* "America/Bogota"
* "Europe/Moscow"
* "Europe/Athens"
* "Europe/Berlin"
* "Europe/London"
* "Europe/Madrid"
* "Europe/Paris"
* "Europe/Warsaw"
* "Australia/Sydney"
* "Australia/Brisbane"
* "Australia/Adelaide"
* "Australia/ACT"
* "Asia/Almaty"
* "Asia/Ashkhabad"
* "Asia/Tokyo"
* "Asia/Taipei"
* "Asia/Singapore"
* "Asia/Shanghai"
* "Asia/Seoul"
* "Asia/Tehran"
* "Asia/Dubai"
* "Asia/Kolkata"
* "Asia/Hong_Kong"
* "Asia/Bangkok"
* "Pacific/Auckland"
* "Pacific/Chatham"
* "Pacific/Fakaofo"
* "Pacific/Honolulu"

## time_frames
_array_. Timezone used when displaying date/time information on the various axes. 

List of time frames visible in timeframes picker at the chart bottom-left. Each of those buttons on its left side switches time frame of the chart. Switching time frame means:

1. switch the chart resolution
2. force the chart bars to scale horizontally to have the whole requested range visible

```javascript
time_frames: [
    {text:"1m",resolution:"1"},
    {text:"5m",resolution:"5"},
    {text:"15m",resolution:"15"},
    {text:"30m",resolution:"30"},
    {text:"1h",resolution:"60"},
    {text:"6h",resolution:"360"},
    {text:"12h",resolution:"720"},
    {text:"1d",resolution:"D"},
    {text:"5d",resolution:"5D"},
    {text:"1y",resolution:"30D"}
]
```

A time frame is an object containing both a text and resolution properties.

_I.e., clicking 1Y will make the chart to switch resolution to 1D and to scale to show all bars for 1 year back. Each time frame has its own chart resolution._

***

# Withdraw

```javascript
  "Withdraw": {
    "MinimumVerificationLevel": 0
  },
```

## MinimumVerificationLevel
_integer_. The minimum verification level a user account must have in order to withdraw.

***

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

***

# TickerData
```javascript
{
  "TickerData": {
    "defaultInterval": 86400
  },
}
```

## defaultInterval
_integer_. Specifies in seconds how frequently to obtain ticker updates. Default is 60 — one minute. Configuring this value will change the default subscribed interval of the ticker component as well as the TradingView charts. Supported values are: 60, 300, 900, 1800, 3600, 7200, 14400, 21600, 43200, 86400, 604800, 2419200, 9676800, 125798400.
