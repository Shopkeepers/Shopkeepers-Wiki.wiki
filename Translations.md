### Default translations

The by default supported/included languages are currently:
* English (`en-default`, default)
* German (`de`)

You can switch to a different translation by changing the `language` setting inside the [[Configuration]]. For example, set it to `language: de` to use the included german translation.

### For all other languages we rely on contributions from the community!

For any other language you will have to either create your own translation, or check out the [Shopkeepers-Translations project](https://github.com/Shopkeepers/Translations) if someone else has already created a translation for your language and your version of Shopkeepers. If no such translation exists yet, or the existing one has errors, **consider contributing**!

### Using custom translations

In order to use a custom translation, create a file named `language-<languageKey>.yml` inside the plugin's data folder. Make sure to encode the file in **UTF8**. The text editor [Notepad++](https://notepad-plus-plus.org/) for example allows you to easily determine and change the encoding of your file. Try to use UTF8 right from the beginning (before creating your translation, or copying one into the file), because changing the file encoding in retrospect might break special characters.

Once your translation file is setup, you can then change the config setting to
```
language: <languageKey>
```
and reload the plugin to let it load your custom translation from that language file.
