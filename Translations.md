APEX Web is capable of being translated into multiple languages. You can also use English translations to modify any prompts you see in APEX Web.

**It is recommended that clients execute wanted config-textual changes before setting up translations, as updating them post translation template generation can cause the need for a re-run of the entire translation workflow.**

# Creating and updating a translation template (.pot file)

The translation template contains all prompts and phrases shown in the APEX Web app, including those found in your own config.js files. To create a translation template:

1. follow the instructions on the Setup page
1. go to the terminal and run `npm run export-pot`
1. you should now see a new file `/local/translation/template.pot`
1. commit the file to your repository so that you can reference it later

# Creating and updating translations (.po files)

Now you can use `template.pot` as a template for translation software like [POEdit](https://poedit.net/). In POEdit, for example, go to `File -> New From POT/PO File...` and select your `template.pot` file to get started. You will be prompted to enter the language of your translation. You can select English if you would just like to modify the prompts.

# Importing your translations
Whether creating or updating translation, this step must be fulfilled.
After you've generated some `.po` files you can import the translations.

1. copy your `.po` files to `/local/translation/`
1. run `npm run import-po`
1. commit the updated `translations.js` file to your repository


***

# Notes
When utilizing site translations you must have a translation file for each language you want to make available to a user. Even if you want one of the languages to be English (the site default), you will need to include an English PO file in order for the user to have the ability to switch between your translated language and English. Otherwise, the user will only be able to select the one language you provided a translation file for.