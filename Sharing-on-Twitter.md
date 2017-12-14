## Native

This is by far the easiest way to share with ShareKit. Using iOS' own native sharing, you don't need to setup an [SHKConfigurator](https://github.com/ShareKit/ShareKit/blob/master/Classes/ShareKit/Configuration/DefaultSHKConfigurator.m) or third-party application with Twitter at all.

### Imports

In your view controller you'll need to import the following header files:

    #import "ShareKit.h"
    #import "SHKiOSTwitter.h"

### Sharing an Item Natively

After adding your dependencies (the header files), it's trivial to share an item:

    // In this example I'm adding "my-image" stored locally.
    UIImage *myImage = [UIImage imageNamed:@"my-image.png"];

    NSString *myTitle = @"This is what I am actually tweeting.";

    SHKItem *item = [SHKItem image:myImage title:myTitle];
    
    // If sharing a web page I need to add a NSURL.
    item.url = [NSURL URLWithString:@"http://github.com"];

    // Share item on twitter
    [SHKiOSTwitter shareItem:item];

Typically this code would be inside of an IBAction.

Of key importance is the usage of **SHKiOSTwitter** and not **SHKTwitter**. SHKTwitter we'll go over next in sharing non-natively.

## Non-Native

### Creating an App on Twitter

Before we can share anything with ShareKit, non-natively, we need to setup our application with [Twitter](http://dev.twitter.com/apps).

![App Setup](http://i.imgur.com/2L4M8gU.png)

Once you've created your app you're going to need your API **key** and **secret**. But first, we have to create our SHKConfigurator.

### Subclassing DefaultSHKConfigurator

Add a new file to your project, and make it a subclass of **DefaultSHKConfigurator** (for the purposes of this guide we're going to call it **MySHKConfigurator**. Once created you should have a very empty implementation file that looks something like this:

    #import "MySHKConfigurator.h"

    @implementation MySHKConfigurator

    @end

It's worth taking a look at [DefaultSHKConfigurator](https://github.com/ShareKit/ShareKit/blob/master/Classes/ShareKit/Configuration/DefaultSHKConfigurator.m) to see all the settings we can set, but for now we're just going to show what we need to add.

    #import "MySHKConfigurator.h"

    @implementation MySHKConfigurator

    // Twitter Settings

    - (NSNumber*)forcePreIOS5TwitterAccess {
        return [NSNumber numberWithBool:true];
    }


    - (NSString*)twitterConsumerKey {
        return @"my-public-key";
    }

    - (NSString*)twitterSecret {
        return @"my-secret-key";
    }

    // You need to set this if using OAuth, see note above (xAuth users can skip it)
    - (NSString*)twitterCallbackUrl {
        return @"";
    }

    // In all likelihood you're not using XAuth and can leave this be.
    - (NSNumber*)twitterUseXAuth {
        return [NSNumber numberWithInt:0];
    }

    // Enter your app's twitter account if you'd like to ask the user to follow it when logging in. (Only for xAuth)
    - (NSString*)twitterUsername {
        return @"github";
    }

    @end

These settings correspond to my application settings on dev.twitter.com:

![App Settings](http://i.imgur.com/YlTcfuj.png)

_Notice the **read/write** permissions._

With our SHKConfigurator settings in place, we're ready to start sharing.

### Sharing an Item Non-natively

We share the same way as we would native, with some key distinctions, first our imports:

    #import <ShareKit/ShareKit.h>
    #import <ShareKit/SHKTwitter.h>

Setting our shareable item is the same as before:

    SHKItem *item = [[SHKItem alloc] init];
    item.title = @"This is what I am actually tweeting.";

    // If sharing a web page I need to add a NSURL.
    item.url = [NSURL URLWithString:@"http://github.com"];

    // In this example I'm adding "my-image" stored locally.
    item.image = [UIImage imageNamed:@"my-image.png"];

However, sharing that item requires a bit more logic, as native iOS sharing was doing some heavy lifting for us:

    // Share item on twitter
    SHKTwitter *twitter = [[SHKTwitter alloc] init];
 
    // Check if the user has authorized our application
    if ([twitter isAuthorized])
    {
        [twitter setItem:item];
        [twitter share];
    }
    else
    {
        // uh-oh they haven't authorized our app,
        // prompt them to authorize
        [twitter promptAuthorization];
    }

The final thing we need to do before the previous code will work is setting our MySHKConfigurator so ShareKit knows our app settings, we do this as early as possible, so in the AppDelegate.

### Configuring ShareKit

    #import "MySHKConfigurator.h"
    #import "SHKConfiguration.h"

    @implementation MyAppDelegate

    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
    
        MySHKConfigurator *configurator = [[MySHKConfigurator alloc] init];
        [MySHKConfigurator sharedInstanceWithConfigurator:configurator];
        return YES;
    }

_Notice the inclusing of the **SHKConfiguration** **AND** **MySHKConfigurator** in our AppDelegate._


With this you should at the very least have a working implementation of sharing with Twitter on your application.

Now it's time to dive into the code and make it work for you. 