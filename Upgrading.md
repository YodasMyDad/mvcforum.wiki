The best way to upgrade MvcForum is to fork the master repo and follow the customisation guidelines listed in the Customise page

https://github.com/YodasMyDad/mvcforum/wiki/Customising

### Source Code

Just pull down the latest changes and merge using your preferred tool.

### Compiled Version

If you are using a compiled version, because you are not customising the core code. Then to upgrade, you need to do the following:

Download the new compiled version, you then need to merge/compare the following files.

 -- Merge Web.Config  
 -- Merge forum.config  
 -- Make sure you have the App_Data/Plugins folder  
 -- Merge language file

Then just overwrite the remaining files with the ones on the compiled folder.

v2 Upgrade, if you are upgrading to v2, I would suggest you delete the old bin folder too and copy over the current one. Because the namespaces changed and there was a big refactor a lot of dll's changed and the badges are no longer located in the bin folder. All plugins go in the plugins folder.

### Database

MvcForum uses Entity Framework migrations, which are configured to kick in on App_Start so you don't need to do anything. It should auto migrate the database, and add/remove the tables/fields needed.