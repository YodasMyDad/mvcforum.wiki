There are several ways to install the forum, below is a break down. 

**Source Code**

1. Create a Fork on Github
2. Download the source in a zip from Github

*Developer Note:*  
Before you build in Visual Studio, you must enable Nuget Package Restore so all the Nuget dependencies are downloaded

**Compiled Version**

1. Download Zip from the Github releases tab
2. [Web Platform Installer](http://www.microsoft.com/web/gallery/install.aspx?appid=MVCForum)
3. Nuget - [https://www.nuget.org/packages/TheMVCForum/](https://www.nuget.org/packages/TheMVCForum/) 

`Install-Package TheMVCForum`

*Nuget Notes*  
To install using Nuget, make sure you have a blank project where you intend to install MVCForum.   
If you need to keep files in the project, Nuget will prompt you to overwrite the web.config. The easiest way is to confirm this, and then once installed open the web.config and put your changes back in OR don't accept then download the MVCForum web.config from github and manually merge in our required sections.

**IMPORTANT: Once you have chosen your method, all you need to do is open the web.config and update the connection string to point to your database/SQL Server instance**

**SQL Express** - Change YourDataBaseName to your database name

`<add name="MVCForumContext" connectionString="data source=.\SQLExpress;database=YourDataBaseName;Trusted_Connection=True;" providerName="System.Data.SqlClient" />`

**SQL CE** - Just make sure this is the only connection string

`<add name="MVCForumContext" connectionString="Data Source=|DataDirectory|\MVCForum.sdf" providerName="System.Data.SqlServerCe.4.0" />`