In your instance of APEX Web you should see a `/local/product-icons` folder. Inside you should see a list of product icons which are used in the app by default. You can change any of the files you see there. 

If you want to add a logo for a currency you don't already see, just add an entry for it in `/local/product-manifest.json` and the app will automatically pick it up.

The file looks like this:

```javascript
{
    "BTC": { "iconFileName": "btc-48px.svg", "productColor": "#EA973D"},
    "USD": { "iconFileName": "usd-48px.svg", "productColor": "#8ADB44"},
    "ETH": { "iconFileName": "eth-48px.svg", "productColor": "#677FE3"},
    "LTC": { "iconFileName": "ltc-48px.svg", "productColor": "#CAC6C6"},
    "BCC": { "iconFileName": "bcc-48px.svg", "productColor": "#EA973E"},
    "XRP": { "iconFileName": "xrp-48px.svg", "productColor": "#4BA8DF"},
    "USDT": { "iconFileName": "usdt-48px.svg", "productColor": "#4F9E7D"},
    "XMR": { "iconFileName": "xmr-48px.svg", "productColor": "#ED6F2E"},
    "ZEC": { "iconFileName": "zec-48px.svg", "productColor": "#E3B458"},
    "DASH": { "iconFileName": "dash-48px.svg", "productColor": "#3974B7"},
    "OMG": { "iconFileName": "omg-48px.svg", "productColor": "#2A55E7"},
    "DOGE": { "iconFileName": "doge-48px.svg", "productColor": "#BEA64A"},
    "EUR": { "iconFileName": "eur-48px.svg", "productColor": "#408EF1"},
    "EOS": { "iconFileName": "eos-48px.svg", "productColor": "#000000"},
    "REP": { "iconFileName": "rep-48px.svg", "productColor": "#592E50"},
    "CVC": { "iconFileName": "cvc-48px.svg", "productColor": "#5EAD4E"},
    "BCH": { "iconFileName": "bch-48px.svg", "productColor": "#8dc252"}
}
```
The format is as follows:
- `key` product symbol of the currency/product
- `iconFileName` filename of the icon as seen within the `/local/product-icons` folder.
- `productColor` accent color used on wallets/balances user interface for this product