So you have a cool landing page. Great! What do you have to do to your landing to get it wired up to the exchange app? Let's dive right in...

First, make sure you have access to your new GitHub repository, provided by AlphaPoint. It should have the prefix `v3` so it'll be something like `https://github.com/alphapoint/v3yourexchange`. Next, do the following:

1. run `git clone <your repository URL>`
1. make sure you have `node` and `npm` installed
1. run `npm install`

This setup step will allow you to take advantage of scripts that help with translations and upgrading to the latest version of APEX Web. It will also allow you to...

# Run APEX Web locally

In your repository directory, run `npm run serve`. This will run a simple web server which will show you what your exchange looks like.

# Setting up your landing page

Now let's focus on `index.html` which is where you're going to put the HTML from your landing page. 

## Head
The `<head>` tag of your page should look something like this:

```html
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1,shrink-to-fit=no">
    <meta name="theme-color" content="#000000">
    <meta name="referrer" content="none">
    <link rel="manifest" href="/manifest.json">
    <link rel="shortcut icon" href="/favicon.ico">
    <link rel="preconnect" href="https://api_demo.alphapoint.com/WSGateway/">
    <link rel="dns-prefetch" href="https://api_demo.alphapoint.com/WSGateway/">
    <title>APEX Web</title>
    <link href="/static/css/main.css" rel="stylesheet">
  </head>
```
You are free to modify this code however you see fit, provided you maintain the link to `main.css`, which is the principle styling file for APEX Web. We also suggest updating the `preconnect` and `dns-prefetch` to your gateway URL, replacing the usual `wss:` protocol with `https:`. This will moderately accelerate your connection to the API gateway.

If you'd like to style the look of the APEX Web trade UI, you can do so by including an additional CSS file in the head. 

## Body
The `<body>` tag of your page should look something like this:

```html
  <body class="hide">
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <script src="/local/config.js"></script>
    <script src="/local/translation/translations.js"></script>
    <script src="/vendor/polyfills.js"></script>
    <div class="landing-content-container" id="landing">
      ...
    </div>
    <script type="text/javascript" src="/static/js/main.js"></script>
  </body>
```
The `hide` class on body will keep the page from flashing on initial page load. 

It's essential that you maintain the link to `/local/config.js`, `/local/translation/translations.js`, `/vendor/polyfills.js`, and `/static/js/main.js`. You should put your landing page HTML, as well as any links or script tags, within a `<div>` with the ID of `landing`. These will be hidden once APEX Web starts up.

## Third Party Scripts

In general, you should be cautious about using third party scripts on your landing page that use event handlers, as the entirety of your landing page will be hidden when APEX Web starts up.

For other scripts, in particular floating chat windows like Zen Desk, etc., we recommend including references to those scripts either at the bottom of the `<body>` tag or the bottom of the `<head>` tag, in order to keep those scripts running on both your landing page and on the trade UI.

## Other Pages

It's common practice to have other pages on your site, including a privacy policy, terms and conditions, or other information about your exchange/company. These pages should **not** include references to `main.js` as this may cause unwanted behavior on these other pages of your site.