## Source Code

MvcForum is build on ASP.NET v4.7.1 using MVC 5 and also uses C# 7 features. Because of this it is advised to use Visual Studio 2017 to make changes / extend the source.

## Installing

Just create a blank MS SQL database and update the connection string in the web.config to point to the database with the correct credentials. Example below

`<add name="MVCForumContext" connectionString="data source=.\SQLExpress;database=YourDataBaseName;Trusted_Connection=True;" providerName="System.Data.SqlClient" />`