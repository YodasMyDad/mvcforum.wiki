As of version 1.7 the forum uses Entity Framework 6 code first migrations to handle the creation and updating of tables and fields. You can find more [out about EF Migrations here](http://www.asp.net/mvc/overview/getting-started/getting-started-with-ef-using-mvc/migrations-and-deployment-with-the-entity-framework-in-an-asp-net-mvc-application).

This makes it really easy to add custom fields and tables, just by adding some of your own code.

# Adding A New Custom Table

I'm going to walk you through exactly what we did to add the **BannedWord** table - To do this we just need to create two files. One is the Domain model and the other is the mapping file.

**1) Add your Domain Model**

MVCForum.Domain > DomainModel

Your domain model is what you code against/with throughout your application. The name of your class will be the name of your table, so create a class called BannedWord and then add in the properties we want to have as fields in the database.

Add a Constuctor and assign Id to GuidComb.GenerateComb() as this gives us sequential Guids and helps with SQL performance. Here is my domain class for the BannedWord table.

    using System; 
    using MVCForum.Utilities; 
    namespace MVCForum.Domain.DomainModel {  
        public class BannedWord  {  
            public BannedWord() { 
                Id = GuidComb.GenerateComb(); 
            }  
            public Guid Id { get; set; }  
            public string Word { get; set; }  
            public DateTime DateAdded { get; set; }
            public bool? IsStopWord { get; set; } 
        }
    }

**2) Map Model to the database**

MVCForum.Data > Mapping

Now we just need to create a Mapping class for this domain model. This one will be pretty simple as we are not doing any joins with other tables. If you want to see how joins are mapped, then have a look in the TopicMapping.cs file.

As you can see we are specifying on the properties how we want the fields created in the Database. Required fields, max length etc...

    using System.Data.Entity.ModelConfiguration; 
    using MVCForum.Domain.DomainModel; 
    namespace MVCForum.Data.Mapping {  
        public class BannedWordMapping : EntityTypeConfiguration<BannedWord> {  
            public BannedWordMapping() 
            { 
              HasKey(x => x.Id);
              Property(x => x.Id).IsRequired();
              Property(x => x.Word).IsRequired().HasMaxLength(75);
              Property(x => x.DateAdded).IsRequired();
              Property(x => x.IsStopWord).IsOptional();
            } 
        } 
    } 

Once this is done we need to hook up the table with the Entity Framework context.

MVCForum.Data > Context > MVCForumContext.cs

Add this line where the other DbSet's for the existing tables are

`public DbSet<BannedWord> BannedWord { get; set; }`

That's it. When you build and run the application, Entity Framework will kick in on app start and create the table for you.

That is everything you need to do, to start querying against the database from one of the Repositories. For example I could use the MVCforumcontext and  now get back all BannedWord's ordered by date added like so.

`_context.BannedWord.OrderBy(x => x.DateAdded).ToList()`

# Adding A New Database Field

**NOTE**: _DO NOT MANUALLY ADD THE FIELD TO THE TABLE, Entity Framework will take care of adding it to the table automatically based on your files below_

One of the most common scenarios are people wanting to add in new fields to the database and use them.

As a quick example, let's add a new field to the 'Topic' table. We'll add a new field called 'SubTitle', this will just be a nvarchar(200) field (nullable) that we can allow the user to enter an optional sub title of a topic (_No idea why you would want this, but it's just for example purposes_).

### Topic.cs

And add in the following line and save it (Notice the name is the same as the field name, and you must add virtual)

`public string SubTitle { get; set; }`

### TopicMapping.cs

Then in your TopicMapping file add the following line, to tell SQL about the new property/field

`Property(x => x.SubTitle).IsOptional().HasMaxLength(200);`

Rebuild and run the application, Entity Framework will add the field to the table on startup. Once you have done this, you could remove both these lines and rebuild and run. It would then delete the field from the table. 

# ViewModels

If you are trying to add specific functionality to existing entities like Topics or Posts, then don't forget about ViewModels. We use ViewModels to send and receive data from Controllers to views. We try not to send Domain Models on their own.

[https://github.com/leen3o/mvcforum/tree/master/MVCForum.Website/ViewModels](https://github.com/leen3o/mvcforum/tree/master/MVCForum.Website/ViewModels)

For example to add this to the 'create topic' you will simply need to add a field called SubTitle to the 'CreateTopicViewModel' and then you would need to map it onto the domain model in the controller or via a viewmodel mapping method.

Example of some ViewModel mappings can be found in this file:

[https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/ViewModels/Mapping/ViewModelMapping.cs](https://github.com/leen3o/mvcforum/blob/master/MVCForum.Website/ViewModels/Mapping/ViewModelMapping.cs)