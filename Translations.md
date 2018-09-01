APEX Web is capable of being translated into multiple languages. You can also use English translations to modify any prompts you see in APEX Web.

# Creating a translation template

The translation template contains all prompts and phrases shown in the APEX Web app, including those found in your own config.js files. To create a translation template:

1. follow the instructions on the Setup page
1. go to the terminal and run `npm run export-pot`
1. you should now see a new file `/local/translation/template.pot`
1. commit the file to your repository so that you can reference it later

Now you can use `template.pot` as a template for translation software like [POEdit](https://poedit.net/).

# Importing your translations

After you've generated some `.po` files you can import the translations.

1. copy your `.po` files to `/local/translation/`
1. run `npm run import-po`
1. commit the updated `translations.js` file to your repository