If you want to customise MvcForum the best way to start is to fork the master repo. Ideally you want to customise your forum without editing any core source code, so when new features are pushed it will make it easier for you to merge these in and upgrade the forum. Listed below are some examples of doing this.

#### Partial Classes

Majority of the main models, services, controllers and interfaces are partial classes. So, you can create another partial class of the same type and extend the class without having to change the main source code. 

You will need to create your partial class in the same project as the class you are extending, and make sure it has the same namespace.

For more information on partial classes see below:

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods

#### Overriding Actions

Pretty much all ActionResults on the Controllers are virtual. This means, if you need to change an existing Action to get some other data or do custom logic, then it should be fairly easy to do.

Just create another Controller and inherit from the controller you want to change, then just override the Action in question. Example below of overriding the `ListMainCategories()` Action on the Category Controller. I have created a new class called `MyCategoryController` and just inherited the main `CategoryController`.

```c#
public class MyCategoryController : CategoryController
{
    /// <inheritdoc />
    public MyCategoryController(ILoggingService loggingService, IMembershipService membershipService, 
        ILocalizationService localizationService, IRoleService roleService, ICategoryService categoryService, 
        ISettingsService settingsService, ITopicService topicService, ICacheService cacheService, IPostService postService, 
        IPollService pollService, IVoteService voteService, IFavouriteService favouriteService, IMvcForumContext context, 
        INotificationService notificationService) 
        : base(loggingService, membershipService, localizationService, 
              roleService, categoryService, settingsService, topicService, 
              cacheService, postService, pollService, voteService, favouriteService, 
              context, notificationService)
    {
    }

    /// Here I'm overriding the action
    public override PartialViewResult ListMainCategories()
    {
        var catViewModel = new CategoryListSummaryViewModel
        {
            // Do My Custom Logic
        };
        return PartialView("ListMainCategories", catViewModel);
    }
}
```
#### Custom & Extended Data

If you want to store custom data, then in v2 this has been made easy using the new ExtendedData collections. Extended data is available on the following entities.

- Post
- Topic
- TopicTag
- Category
- Section
- Poll
- PollAnswer
- Badge
- Settings
- MembershipUser

Below are some examples of using ExtendedData. It's the same for any Entity that has ExtendedData as a property. One thing to note, is you MUST use the helper extension method to save your data on the entity.

**Saving Data**

Data saved must have a key and be a string. For complex objects you need to save with Json.NET as shown below.

```c#
Entity.SetExtendedDataValue("MyKey", "Some string value");
```

```c#
Entity.SetExtendedDataValue("MyKey", JsonConvert.SerializeObject(MyObject));
```

**Getting Data**

```c#
var myDataItems = Entity.GetExtendedDataItem("MyKey")
```

Once you have the data you can deserialize the object using Json.Net. 

```c#
JsonConvert.DeserializeObject<List<Entity>>(myDataItems);
```

**Deleting Data**

```c#
Entity.RemoveExtendedDataItem("MyKey")
```

Once you have deleted or set extended data you will need to save the entity via Entity Framework i.e. context.SaveChanges().

#### Pipelines

New in v2 are pipelines, this was added to make it easier to share some common logic and also to make it easier for customising key parts of forum logic. Currently we use pipelines only for the following operations:

- Category (Create, Edit, Delete)
- MembershipUserPoints (Create, Delete)
- Post (Create, Edit, Delete, Move)
- Topic (Create, Edit, Delete)
- MembershipUser (Login, Register, Create, Edit, Delete)

Pipelines are very easy to make, and are just small bits of logic which are executed in order. They are defined in the plugins section of the forum.config and you can easily create your own logic and slot it in the pipeline wherever you want. i.e. You might want to override the MembershipUser create and login to use an external database. 

**Pipeline Examples**

Have a look at the current pipelines to get more of an idea of how they work. It is just a case of implementing `IPipe<IPipelineProcess<Entity>>`

https://github.com/YodasMyDad/mvcforum/tree/master/MvcForum.Plugins/Pipelines

**Forum.config** example for the Category Create pipeline, they are executed in the order shown.

```xml
<plugin name="PipelinesCategoryCreate" value="MvcForum.Plugins.Pipelines.Category.CategoryPermissionsPipe,
       MvcForum.Plugins.Pipelines.Category.CategorySpamPipe,
       MvcForum.Plugins.Pipelines.Category.CategoryCreateEditPipe,
       MvcForum.Plugins.Pipelines.Category.CategoryFilesPipe" />
```
#### Storage Provider

Currently we only have one provider which is the DiskProvider and this take cares of saving files to disk. If you would like to swap this out and use your own Provider (i.e Azure Blob storage) then you just implement the `IStorageProvider` interface and update the forum.config to point to your own provider class.

#### Background Tasks

Previously we have used Quartz.net for scheduled tasks, however in v2 this was removed and we have moved to Hangfire which is a fantastic plugin for dealing with Scheduled/Background tasks. To read more about how to use Hangfire, use the link below.

https://github.com/HangfireIO/Hangfire#usage