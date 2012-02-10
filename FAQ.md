**Q: I have added ShareKit to my project as submodule. How can I update it?**

A: It is done in terminal. Assuming you are in your project' root directory, go to ShareKit directory: 

    cd Submodules/ShareKit

and download newest version of ShareKit:

    git checkout master
    git pull

It can happen, that also ShareKit is using newer version of its submodules, or some new are added. Make sure you download them too(*):

    git submodule init    
    git submodule update

Now you should tell your project, that ShareKit has been updated. Go to back your project root:

    cd ../..

Your project git repo treats submodules as a reference to particular commit - now git updates the reference to actual ShareKit's commit:

    git add Submodules/ShareKit
    git commit -m 'ShareKit updated to the newest version'

(*) if you look at some of the submodules original repo on github (say facebook-ios-sdk), you may notice, that there is newer commit, than that you got with submodule update. This is because submodule update does checkout submodule to the commit specified in ShareKit, which may not be the latest in original submodule's repo.

**Q: How can I customize ShareKit's action sheet? I do not need "more..." button and just need to always show some specific services only. Say Twitter, Facebook and Mail.**

The best solution **in this case** is **not to use ShareKit's action sheet** at all. Create your own UIActionSheet with three buttons, and simply call [ShareKit's convenience methods][1]. The benefit is, that you do not change ShareKit's code, and can get its updates easily, if you add it as submodule (see [installation][2]). Another difference is, that original ShareKit's action sheet shows most recently used service on top - you may not need this. Example:
```objective-c
#import "SHK.h" //include the ShareKit's header at the top of your class

- (void)showShareActionSheet {    
     
    NSString *actionSheetTitle = [NSString stringWithFormat:NSLocalizedString(@"Share", nil)];
       
    UIActionSheet *actionSheet = [[UIActionSheet alloc] initWithTitle:actionSheetTitle 
                                                             delegate:self 
                                                    cancelButtonTitle:nil
                                               destructiveButtonTitle:nil 
                                                    otherButtonTitles:@"ReadItLater", @"Twitter", nil];
    
    if ([MFMailComposeViewController canSendMail]) [actionSheet addButtonWithTitle:SHKLocalizedString(@"Email",nil)];
   
    [actionSheet addButtonWithTitle:NSLocalizedString(@"Cancel", @"Cancel button title")];
    actionSheet.cancelButtonIndex = actionSheet.numberOfButtons-1;
    
    actionSheet.actionSheetStyle = UIActionSheetStyleBlackTranslucent;
    
    // Display the action sheet
    [actionSheet showInView:self.view];
    [actionSheet release];
}

- (void)actionSheet:(UIActionSheet *)actionSheet clickedButtonAtIndex:(NSInteger)buttonIndex {
    
    if (buttonIndex == actionSheet.cancelButtonIndex) return;
    
    NSDictionary *table = [[NSDictionary alloc] initWithObjectsAndKeys:@"SHKTwitter", @"Twitter", @"SHKFacebook", @"Facebook", @"SHKMail", SHKLocalizedString(@"Email", nil), nil];
    NSString *sharersName = [actionSheet buttonTitleAtIndex:buttonIndex];
    
    Class SharersClass = NSClassFromString([table objectForKey:sharersName]);
    [table release];
    
    // Create the item to share (in this example, a url)
    NSURL *url = [NSURL URLWithString:@"http://getsharekit.com"];
    SHKItem *item = [SHKItem URL:url title:@"ShareKit is Awesome!"];
        
    //call chosen sharer's convenience method. From this point on everything else is handled by ShareKit.
    [SharersClass performSelector:@selector(shareItem:) withObject:item];    
}
```

  [1]: http://www.getsharekit.com/docs/#specific-service
  [2]: https://github.com/ShareKit/ShareKit/wiki/Installing-sharekit

**Q: Is it possible to make the shared item text or title slightly different for each sharer service?**

A: YES. You can use SHKCustomActionSheet, and override
```objective-c
- (void)dismissWithClickedButtonIndex:(NSInteger)buttonIndex animated:(BOOL)animate
{
    [self changeItemForService:buttonIndex];
    [super dismissWithClickedButtonIndex:buttonIndex animated:animated];  
}

- (void)changeItemForService:(NSInteger)buttonIndex
{
    if (buttonIndex == 1) {
        self.item.text = [self.item.text stringByAppendingString:@"suffix for service 1"];
    }
}
```
if you do this, it is recommended that you first copy SHKCustomActionSheet.m file outside of ShareKit submodule folder, and replace the file in the project instead of original ShareKit version. Then edit the "outside" file. This way it will not interfere with ShareKit submodule updates. 

**Q: How can I contribute to the project?**

* the biggest help is to test, or at least review pull requests. The more people test or judge pull requests, the greater is the speed of innovations. The better ShareKit becomes. How to test a pull request:
    1. Make and checkout a new test branch from master on your repo.
```
git checkout master
git branch test<Feature>
git checkout test<Feature>
```
    2. Synchronize it with upstream master (ShareKit's master), so that it is up to date
```
git fetch upstream
git merge upstream/master
```
    3. add remote pull requester's fork to your git repo as a remote
```
git remote add <requester> git@github.com:<requester>/ShareKit.git
```
    4. find pull request's branch and pull this branch to your new test branch
```
git fetch <requester>
git merge <requester>/<pull request's branch>
```
    5. test and give feedback
* compare your language's localizable.strings file with english. If there are some strings missing, please add them and make a pull request. You do not have to got through the whole english file - the newly added strings should be at the end of the english file. If your language is missing, please consider making a translation.
* read through the issues from time to time. Some of them are not issues, but new ideas. You can express an opinion - is it useful? Or harmful? Too specific or too complicating?? Why do you think so?
* if you see some issues you can help to resolve, do so.
* if you have any issue, crash etc please report it (if possible, include crash report too)
* if you think of some enhancement, or missing feature, open an issue.
* if you have any pull request on original ShareKit, or made an adjustment on your fork, and think that it would be benefit for the community, feel free to open a pull request

**Q: I would like to add a new sharer. Where to start?**

All the necessary information is [here](https://github.com/ShareKit/ShareKit/wiki/New-service-creator's-guidelines).


**Q: I see ShareKit is translated to many languages. I have noticed, that in my app ShareKit speaks only languages my app speaks too.**

You must set CFBundleAllowMixedLocalizations (or "Localized resources can be mixed” in XCode) to YES to allow frameworks to use extra languages.

**Q: Is there any way to find username logged in each service?**

Yes. There are two ways services interact with ShareKit - some store credentials in user's keychain, some do not. If they do not, you have to fetch available user info (e.g. username):
```
[SHKFacebook getUserInfo];
```
or
```
[SHKTwitter getUserInfo];
```
The user info is then fetched and stored in kSHK<sharerName>UserInfo> key in NSUserDefaults. You might want to wait for `@"SHKSendDidFinish"` notification and then update your UI. Some examples how to retrieve actual user names are bellow:

Facebook:
```objective-c
    NSDictionary *facebookUserInfo = [[NSUserDefaults standardUserDefaults] objectForKey:@"kSHKFacebookUserInfo"];
    NSString *fbUserName = [facebookUserInfo objectForKey:@"name"];
```
Twitter (pre iOS 5. In iOS 5 you have to ask account framework for available twitter users):
```objective-c
    NSDictionary *twitterUserInfo = [[NSUserDefaults standardUserDefaults] objectForKey:@"kSHKTwitterUserInfo"];
    NSString *twUserName = [twitterUserInfo objectForKey:@"screen_name"];
```
basic (non OAuth) sharers (sharer ID is a name of the sharer's class, e.g. SHKTumblr):
```objective-c
    [SHK getAuthValueForKey:@"username" forSharer:sharerId];
```
or some sharers (Tumblr, Google reader) use email as username:
```objective-c
    [SHK getAuthValueForKey:@"email" forSharer:sharerId];
```

**Q: How can I enable thorough debug console output for ShareKit?**

Uncomment line 33 in `DefaultSHKConfigurator.h`

**Q: Can I enable auto–share for certain services?**

Yes. Some sharers is auto-share disabled by default. The easiest way to enable auto–share is to create a class Category for each SHKSharer and override `- (BOOL)shouldAutoShare` method. For example:
```objective-c
// SHK+Autoshare.h
#import "SHKTwitter.h"
#import "SHKFacebook.h"

@interface SHKTwitter(Autoshare)
@end

@interface SHKFacebook(Autoshare)
@end
```

```objective-c
// SHK+Autoshare.m
#import "SHK+Autoshare.h"

@implementation SHKTwitter(Autoshare)
- (BOOL)shouldAutoShare { return YES; }
@end

@implementation SHKFacebook(Autoshare)
- (BOOL)shouldAutoShare { return YES; }
@end
```

**Q: Is there a flowchart of ShareKit's workflow?**

Yes. You can find them in [downloads](https://github.com/ShareKit/ShareKit/downloads) section. They are of high level, some details are simplified in order to get an overall picture how SHK works. White objects are a functionality of base sharer classes (`SHKSharer` and `SHKOAuthSharer`. Blue objects are the responsibility of specific sharer subclasses. Yellow are settings from `DefaultSHKConfigurator`.