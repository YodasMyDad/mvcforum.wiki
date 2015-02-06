Badges are awarded to forum users when certain milestones are achieved. For example, there is a simple badge awarded on the first anniversary of a user's registration. MVCForum ships with several badge examples.

The badge system is highly configurable allowing you to create your own badges. To understand how the badge system works, you need to understand the difference between badge types and badge instances.

MVCForum understands a set of badge types. Badge types relate to specific events that might occur when users are active in the forum.  For example, one badge type is triggered when a user up-votes a post. When the up-vote occurs MVCForum examines all the badges of type "up-vote" to see if any apply to the specified user. MVCForum ships with two instances of the up-vote badge type: a badge awarded to post authors the first time one of their posts receives an up-vote, and another badge awarded to users after they give their first up-vote.

This means you can have many badges of the same type. It is easy to imagine many instances of the up-vote badge type: an instance awarded when you make 100 up-votes, an instance awarded when you receive 30 up-votes in a month, and so on.

MVCForum allows you to create new instances of existing badge types, and also to define your own badge types.

# Creating a New Badge Type

## Step 1: Create a New Badge Interface

In this example we will create a new badge type that is awarded when a post is down-voted. "DownVote" will be our new badge type, and you can imagine instances such as "Sceptical" awarded to users who do a lot of down-voting.

Each badge type is defined by a specific interface that you create. The interface classes live in the "MVCForum.Domain" assembly, in the "Interfaces/Badges" folder.

Your new interface MUST inherit from the IBadge interface:

    public interface IVoteDownBadge : IBadge {
    }

Your interface is complete.

## Step 2: Define the Badge Type and Qualified Name in Code

So that MVCForum can manage the badges at run time you need to declare some values in the "Badge" domain class. This class is contained in "Badge.cs" within the "MVCForum.Domain" assembly in the folder "DomainModel".

Add an enumeration value for your new badge type:

    public enum BadgeType {
        VoteUp,
        MarkAsSolution,
        Time,
        VoteDown
    }
 
Map the interface's fully qualified name to the new badge type: 

    public static readonly Dictionary<BadgeType, string> BadgeClassNames = new Dictionary<BadgeType, string>
                                                    {
                                                        {BadgeType.VoteUp, "MVCForum.Domain.Interfaces.Badges.IVoteUpBadge"},
                                                        {BadgeType.MarkAsSolution, "MVCForum.Domain.Interfaces.Badges.IMarkAsSolutionBadge"},
                                                        {BadgeType.Time, "MVCForum.Domain.Interfaces.Badges.ITimeBadge"},
                                                        {BadgeType.VoteDown, "MVCForum.Domain.Interfaces.Badges.IVoteDownBadge"}
    };
 

(You only need to do steps 1 and 2 to define a new badge type. The remaining steps are concerned with using the new type.)

## Step 3: Modify a View and a Controller to Process Your New Badges

The class "BadgeController" handles badge update requests. Make a new action in this controller to trigger processing for your new badge type, for example:

    [HttpPost]
    public void VoteDownPost(VoteDownBadgeViewModel voteDownBadgeViewModel)
    {
        using (var unitOfwork = UnitOfWorkManager.NewUnitOfWork())
        {
            try {                    
                var post = _postService.Get(voteDownBadgeViewModel.PostId);
                var currentUser = MembershipService.GetUser(User.Identity.Name);

                var badgeAwarded = _badgeService.ProcessBadge(BadgeType.VoteDown, currentUser) |
                           _badgeService.ProcessBadge(BadgeType.VoteDown, post.User);
            
                if (badgeAwarded)
                {
                    unitOfwork.Commit();
                }
            }
            catch (Exception ex)
            {
                unitOfwork.Rollback();
                LoggingService.Error(ex);
            }
        }
    }

In this action, a view model containing the post id of the down-voted post is passed. The action then retrieves the logged on user, plus the owner of the post. It then calls for badge processing using the down-vote badge type. It does this twice: once for the user making the vote down (current user) and then for the user owning the post.

This example code implies the existence of two instances of the down-vote badge: one awarded to the user making the down-vote and one awarded to the user receiving the down-vote. These badges are different, but they are the same type of badge.

Typically the controller actions that call for badge processing are themselves called via Ajax when an activity takes place in the forum, in this case a user down-voting a post.

# Creating an Instance of a Badge Type

## Step 1: Create a Class

Badge instances equate to classes, so create a new class:

    public class MyBadgeInstance {
    }

You can create this in any assembly. You will need to reference the MVCForum dll named "MVCForum.Domain.dll".

## Step 2: Inherit from the Badge Type Interface

Each badge type in the system is defined by an interface. For example, the up-vote badge type is defined by the interface IVoteUpBadge,  which is part of the "MVCForum.Domain.Interfaces.Badges" namespace.

To make a new instance of a badge type you make a class that inherits from the required badge type interface. For example:

    public class MyBadgeInstance : IVoteUpBadge {
    }

## Step 3: Implement the Rule Method

Badges are awarded according to rules. When you create a badge instance, you must supply the rule. Each badge interface will require you to implement the method `Rule`, typically as follows:

    public class MyBadgeInstance : IVoteUpBadge {
        public bool Rule(MembershipUser user)
        {
            // Example of getting a service within a badge
            // var postService = DependencyResolver.Current.GetService<IPostService>();
            return false;
        }
    }
You can use the MVCForum services to run custom methods to see if the user passed as a parameter should be awarded the badge, and return true if the badge should be awarded. For example, the rule might calculate whether the user has sufficient points to acquire the badge. There are about 10 badges shipped with the forum, so you can check those for examples too.

You can assume that the user has been updated for the related activity BEFORE the rule is called. For example, if the badge is for a certain threshold of votes then you can assume that the triggering vote has already been applied to the user. You can also assume that MVCForum has determined whether or not the user has the badge before the rule is called. In other words by default badges are not awarded twice to the same user.

## Step 4: Decorate the Class with Attributes

MVCForum analyses the badge classes using reflection, and it expects some attributes to be present on each class, as follows:

* Id: specifies a Guid value that uniquely identifies your badge instance 
* Name: a meaningful name for your badge (Uses a language string so can be localised)
* DisplayName: a name used in the web pages for your badge (Uses a language string so can be localised)
* Description: some friendly text describing your badge 
* Image: the name of an image file that will be displayed as the badge
* AwardsPoints: The amount of points the badge awards if it is given to the user

Badge images are found in the forum root Content/Badges so just place your image there and it will be picked up by name.

For example:

    namespace Badge.PosterVoteUp
    {
        [Id("2ac1fc11-2f9e-4d5a-9df4-29715f10b6d1")]
        [Name("PosterVoteUp")]
        [DisplayName("Badge.PosterVoteUpBadge.Name")]
        [Description("Badge.PosterVoteUpBadge.Desc")]
        [Image("PosterVoteUpBadge.png")]
        [AwardsPoints(2)]
        public class PosterVoteUpBadge : IVoteUpBadge
        {
            public bool Rule(MembershipUser user)
            {
                return user.Posts != null && user.Posts.Any(post => post.Votes.Count > 0);
            }
        }
    }  

## Step 5: Build and Copy the Assembly

Compile the assembly that contains your new badge class. Drop the DLL into the MVCForum web apps bin folder. MVCForum will detect and load the new badge at application start up.