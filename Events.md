MVCForum allows you to handle events that occur during forum activity. These Before and After events are provided with MVCForum:

* Badge Awarded
* Post Marked as Solution
* Post/Topic
* User Registration
* Profile Update
* Vote
* Private Message
* Login

In each case two events are thrown, a "before" event and an "after" event. You can add your own code to MVCForum to handle the events.

# Event Types and Event Args

**Common Values**

All event type arguments contain the following members:

**Cancel**

This boolean property allows you to cancel the event in your handler code. If you set this property to "true" then the event will signal the caller to discontinue processing. See the individual "before" event details described below. Note that this value is ignored in the "after" event processing.

### BeforeBadgeAwarded / AfterBadgeAwarded

**Called**

These events are called before and after a badge is awarded to a user.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: BadgeEventArgs  
Usage: Contains the following:

User:  The user that will be awarded the badge.
BadgeType: The badge type to be awarded.
If you set the Cancel property to "true" in the BeforeBadgeAwarded handler then the badge will NOT be awarded to the user.

### BeforeVoteMade / AfterVoteMade

**Called**

These events are called before and after a vote is applied to a post.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: VoteEventArgs  
Usage: Contains the following:

Vote: The vote to be applied.  
Usage: Contains the vote that will be awarded. If you set the Cancel property to "true" in the BeforeVoteMade handler then the vote will NOT be applied.

### BeforeMarkedAsSolution / AfterMarkedAsSolution

**Called**

These events are called before and after a topic is marked as "solved".

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: MarkedAsSolutionEventArgs  
Usage: Contains the following:

Topic: The topic to be solved.
Post: The post that is the proposed solution.
Marker: The user that has marked the post as the solution.
SolutionWriter: The user that wrote the post being marked as the solution.
If you set the Cancel property to "true" in the BeforeMarkedAsSolution handler then the vote will NOT be applied.

### BeforePostMade / AfterPostMade

**Called**

These events are called before and after a post is created.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: PostMadeEventArgs  
Usage: Contains the following:

Post: The new post
If you set the Cancel property to "true" in the BeforePostMade handler then the post will NOT be created.

### BeforeRegisterUser / AfterRegisterUser

**Called**

These events are called before and after a new user is registered (created).

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: RegisterUserEventArgs  
Usage: Contains the following:

User: The new user
CreateStatus: A property that you can set to one of the MembershipCreateStatus values.
If you set the Cancel property to "true" in the BeforeRegisterUser handler then the user will NOT be created.

### BeforeUpdateProfile / AfterUpdateProfile

**Called**

These events are called before and after a user profile is updated.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: UpdateProfileEventArgs  
Usage: Contains the following:

User: The user represented by the profile  
If you set the Cancel property to "true" in the BeforeUpdateProfile handler then the profile will NOT be updated.

# Creating Event Handlers

You can write your own code to handle events. You can handle many MVCForum events in one class.

### Step 1: Create a Class

Create a new class:

    public class MyEventHandlers
    {
    }

You can create this in any assembly. You will need to reference the MVCForum dll named "MVCForum.Domain.dll".

## Step 2: Inherit from the Event Handler Interface

MVCForum will detect your event handlers by reflection. It looks for classes that implement the interface named IEventHandler.

Therefore your event handler class must inherit from this interface:

    public class MyEventHandlers : IEventHandler {
    }

## Step 3: Implement RegisterHandlers Method

Your class must register the events it wants to handle. The IEventHandler interface requires you to implement the method RegisterHandlers . This method will be called when the system is expecting your class to register handlers. The method is passed the event manager instance that contains the events. Use the event manager to access the events and register your handlers. For example:

    public void RegisterHandlers(EventManager theEventManager)
    {
        theEventManager.BeforeBadgeAwarded += BeforeBadgeAwardedHandler;
    }

In the example, the code has registered a handler for the BeforeBadgeAwarded event. The handler will be fired before MVCForum awards a badge. The code might look like this:

    private void BeforeBadgeAwardedHandler(object sender, BadgeEventArgs eventArgs)
    {
        // Do something 
    }

Each event type is passed two parameters: the sending object that raised the event, and a parameter representing the event arguments. The exact nature of this parameter is event specific, see the page on event types for a detailed description.

The "before" event argument contains a boolean property named "Cancel", regardless of the event type. If you set this property to true then the event will tell the caller NOT to continue processing. For example, if you intercept the "BeforeBadgeAwarded" event and set "Cancel" to true, then the badge system will NOT award the badge.

**Note on Unit of Work**
When handling events you must assume that a unit of work has already been established, and that "Commit" or "Rollback" will be called for you.

## Step 4: Build and Copy the Assembly

Compile the assembly that contains your new event handlers. Drop the DLL into the MVCForum web apps bin folder. MVCForum will detect and call your assembly to register handlers at application start up.