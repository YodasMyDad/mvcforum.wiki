We get asked a lot about Single Sign On with the forum. It is possible, but you will need to create some of your own logic to do it.

Below is a semi solution now working in v1.7+... There is a new event that is fired before login

[https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/Controllers/MembersController.cs#L654](https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/Controllers/MembersController.cs#L654)

This allows anyone to hook into this event and get the username and password and do something with it before the standard code deals with it.

I have also created an example of how you create an event handler and also a 'concept' of how you 'might' use it for a single sign on solution.

[https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/Events/ExampleBeforeLogin.cs](https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/Events/ExampleBeforeLogin.cs)

Obviously I realise the down side is they have to login again to the forum, but for now it's a part solution and would allow you to have the login validated from a seperate site.

Also, if you want to go one step further and keep profile information in tact then you could always hook into the AfterUpdateProfile event and sync the profile data between the databases.