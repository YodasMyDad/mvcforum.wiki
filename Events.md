MVCForum allows you to handle events that occur during forum activity. These events are provided with MVCForum:

* Badge Awarded
* Post Marked as Solution
* New Post
* New User
* Profile Update
* New Vote

In each case two events are thrown, a "before" event and an "after" event. You can add your own code to MVCForum to handle the events.

## Event Types and Event Args

### Common Values

All event type arguments contain the following members:

### Cancel

This boolean property allows you to cancel the event in your handler code. If you set this property to "true" then the event will signal the caller to discontinue processing. See the individual "before" event details described below. Note that this value is ignored in the "after" event processing.

## BeforeBadgeAwarded / AfterBadgeAwarded

### Called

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

## BeforeVoteMade / AfterVoteMade

### Called

These events are called before and after a vote is applied to a post.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: VoteEventArgs  
Usage: Contains the following:

Vote: The vote to be applied.  
Usage: Contains the vote that will be awarded. If you set the Cancel property to "true" in the BeforeVoteMade handler then the vote will NOT be applied.

## BeforeMarkedAsSolution / AfterMarkedAsSolution

### Called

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

## BeforePostMade / AfterPostMade

### Called

These events are called before and after a post is created.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: PostMadeEventArgs  
Usage: Contains the following:

Post: The new post
If you set the Cancel property to "true" in the BeforePostMade handler then the post will NOT be created.

## BeforeRegisterUser / AfterRegisterUser

### Called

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

## BeforeUpdateProfile / AfterUpdateProfile

### Called

These events are called before and after a user profile is updated.

**Parameter "sender"**

Type: object  
Usage: the object that has raised the event

**Parameter "args"**

Type: UpdateProfileEventArgs  
Usage: Contains the following:

User: The user represented by the profile
If you set the Cancel property to "true" in the BeforeUpdateProfile handler then the profile will NOT be updated.