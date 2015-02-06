# Adding A New Custom Table

**1) Add your table**

Create your table, making sure you add Id as your primary key and set it to 'uniqueidentifier' as below we set the Id to our CombGuid generator.

Let's create a table called **BannedWord** and have the following fields

_Id [uniqueidentifier] NOT NULL_   
_Word [nvarchar(75)] NOT NULL_   
_DateAdded [datetime] NOT NULL_

**2) Add your Domain Model**

MVCForum.Domain > DomainModel

Your domain model is what you code against/with through out your application. To keep things simple just create a class with the same name as your table and then add in properties to match your fields from the database.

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
        }
    }

**3) Map Model to the database**

MVCForum.Data > Mapping

Firstly we need to create a Mapping class for this domain model you just created. This one will be pretty simple as we are not doing any joins with other tables. If you want to see how joins are mapped, then have a look in the TopicMapping.cs file.

    using System.Data.Entity.ModelConfiguration; 
    using MVCForum.Domain.DomainModel; 
    namespace MVCForum.Data.Mapping {  
        public class BannedWordMapping : EntityTypeConfiguration<BannedWord> {  
            public BannedWordMapping() 
            { 
                HasKey(x => x.Id); 
            } 
        } 
    } 

Once this is done we need to hook up the table with the Entity Framework context. This is very simple and just a couple of lines.

MVCForum.Data > Context > MVCForumContext.cs

Add this line where the other DbSet's for the existing tables are

`public DbSet<BannedWord> BannedWord { get; set; }`

Then at the bottom of this class within the OnModelCreating(DbModelBuilder modelBuilder) method, add this line.

`modelBuilder.Configurations.Add(new BannedWordMapping());`

That's it

That is everything you need to do, to start querying against the database from one of the Repositories. For example I could use the MVCforumcontext and  now get back all BannedWord's ordered by date added like so.

`_context.BannedWord.OrderBy(x => x.DateAdded).ToList()`

# Adding A New Database Field

One of the most common scenarios are people wanting to add in new fields to the database and use them.

A quick example would be adding a new field to the 'Topic' table. We'll add a new field called 'SubTitle' into the Topic table, this is just a nvarchar(200) field (nullable) that we can allow the user to enter an optional sub title of a topic (No idea why you would want this, but its just for example purposes).

Once you have added the field into the DB, its as simple as adding adding two lines of code. Firstly open

MVCForum.Domain.DomainModel.Topic.cs

And add in the following line and save it (Notice the name is the same as the field name, and you must add virtual)

`public string SubTitle { get; set; }`

Rebuild and you are done, this will now read and save the field as long as its present in your objects. 

For example to add this to the 'create topic' you will simply need to add a field called SubTitle to the 'CreateTopicViewModel' and if this field has a value when its received by the createtopic action it will be mapped and saved automatically.