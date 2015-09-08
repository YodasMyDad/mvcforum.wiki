MVCforum supports multiple languages. To create an update Languages you need to go to your admin section

/admin/adminlanguage

Here you can add new language keys and the associated values. Or create a new language and also import and export.

## Using 

Throughout the site, you will see the following ways to get your language strings out into the site

**Views**

`Html.Lang("Some.Key")`  
`Html.LanguageString("Some.Key")`

Both the same. First one introduced as shorter.

**Controllers**

`LocalizationService.GetResourceString("Some.Key")`

## Creating New Language Packs

You can run MVC Forum in any language you wish. However out the box it comes with English (United Kingdom) only. If you want to create a Language Pack for your language then its very easy to do.

**Exporting**

You just need to login into the Admin section of your MVC Forum installation, and go to:

_Languages >> Import/Export >> Select 'English (United Kingdom)' from the top drop down (Export a Language) >> Click Export_

This exports the entire English (United Kingdom) language pack into a CSV, where you'll see all the language keys on the left and the English text values for these keys on the right.

Once you have done this, just go through the CSV and change all the English text in the right column the your language. Then, to make sure it imports correct just RENAME the file to your languages ISO Language code.

**IMPORTANT! Use Google Docs to save the CSV and export OR use NotePad++ and make sure the encoding is set to UTF-8. Excel won't save foreign characters correctly in CSV.**

You can find a list here of all the ISO language codes.

http://www.andiamo.co.uk/resources/iso-language-codes

So for example, if I was making a Chinese (Hong Kong) language file I would rename the CSV to zh-hk.csv or if I was making an English (United States) language file then once I had updated the file contents I'd rename the file en-us.csv. The importer looks at the filename to know what language you are important so it can set the culture as well.

**Importing**

Once you have done the above, importing your new language is very simple. Again go to

_Languages >> Import/Export_

In the bottom dropdown (Import a language) choose the language you are importing. Select your newly created file and click Import. That's it. Your new Language file should now be in the system.

**Setting Your New Language (Default Language)**

Once you have you language in the forum, you can now change the forum to use your language. Just go to your admin section and go to

_Configuration >> Default Language_

Choose your newly created language and click save.

## Batch Updating

If you want to make mass changes to a language, just export the language file update it in Google Docs or NotePad++ and resave (UTF-8 don't forget) and then re-import it. 

Make sure you the language you select from the dropdown, matches the language you are importing back in. The forum will add any new language strings, and update values for any existing ones.

This is a super quick way to change the language/wording to match your own style.