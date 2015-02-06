We have developed the forum with a full theme engine, allowing you to create and add new themes easily.  You can also override root views with custom views to change page structures, and add in advanced functionality as you need.

The forum comes with one theme out of the box called Metro. This theme is what our forum is currently running on.

## Creating A Custom Theme

To create your own custom theme, its as simple as creating a new theme folder in 'Themes' folder giving it a unique name (Try to avoid using spaces in the folder name) and then make sure you have the same folder structure as the main 'Views' tree.

For example, lets say I wanted to create a new Theme called 'MyCleanTheme' I would copy and paste the 'Metro' folder and rename it to 'MyCleanTheme' giving me a folder structure like so (As you can see it mimics the main views folder).

TODO - ADD IMAGE

Once you have this ready, you just need to restart your app (Touch the web.config to recycle the appPool) and then choose your new theme in the 'Configuration' section in the admin.  Once that's changed just open the 'theme.css' in your 'MyCleanTheme' folder and change as you need. You can add new images/replace existing ones etc… all within the CSS.

**Styling With Squishit**

We use a little plugin called Squishit to compress and combine styles and JS files, as this caches everything its a pain to try and style a site with. They have created a fantastic little feature for when you are styling.

When styling, make sure you change the web.config to debug="true" this will stop it from 'Squishing' everything and allow you to debug.

**View Overriding**

The theme engine also has view overriding. A good example of this is the default metro theme that comes with the forum, if you open up the Metro theme folder in the views sub folder you will see it has its own '_Layout.cshtml' this overrides the root _Layout.cshtml in the root views folder.

You can do this for any view you want to change, so if you wanted to change the default view for the Private Messages. Just copy and paste the view into your Theme folder, making sure its mimicking the structure of where the original is placed i.e.

Views
  - PrivateMessage
    - index.cshtml

Now just make the changes you need, and when the private message page is called - Your view will be served instead of the original in the root views.