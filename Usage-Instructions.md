### To Get Started:

Start by reading [Installing plugins](https://premium.wpmudev.org/wpmu-manual/installing-regular-plugins-on-wpmu/) section in our comprehensive [WordPress and WordPress Multisite Manual](https://premium.wpmudev.org/wpmu-manual/) if you are new to WordPress.

Login to your admin panel for WordPress or Multisite and activate the plugin:

*   On regular WordPress installs – visit <span style="color: #4c4c4c;">Plugins</span> and <span style="color: #4c4c4c;">Activate </span>the plugin.
*   For WordPress Multisite installs – Activate it blog-by-blog (say if you wanted to make it a Pro Sites premium plugin), or visit <span style="color: #4c4c4c;">Network Admin -> Plugins</span> and<span style="color: #4c4c4c;">Network Activate</span> the plugin.

_Please note that default permalinks will not work if you are upgrading from Lite to the Full version. You will need to enable Pretty Permalinks._

### Configuring the Settings

Once installed and activated, you will see a new _Wikis_ menu item in your site's dashboard. ![Wiki menu](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-menu.png)

Let's take a look through the settings at _Wikis > Wiki Settings_.

![Wiki - Settings](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Settings.png) The _Wiki Slug_ is what appears in the URL of the users browser. You can change this to whatever best suits the content of your site's wiki. The _Breadcrumbs_ setting allows you to customize the appearance of the breadcrumb trail that displays beneath the wiki title. The _What do want to call wikis_ and _What do want to call sub-wikis_ settings adjust the labels that appear in the breadcrumb trail, and the list of sub-wikis that displays beneath every wiki. The _How should Sub-Wikis be ordered_ setting has 3 options to select from:

*   Menu Order/Order Created will display the sub-wikis exactly as they appear in your wp-admin. You can fine-tune this just like you can with your WordPress pages by entering a numerical value in the Order attribute field when creating/editing a wiki or via Quick Edit.
*   Title will display your wikis alphabetically according to their title.
*   Random is, well, random :)

_What order should Sub-Wikis be ordered_ enables you to set the order as Ascending or Descending depending on what you had selected in the previous setting, and if you create a numerical order for them in the attributes. Note that this will have no effect if you had previously selected the Random option. The _Wiki privileges_ setting is so that you can select the user roles who are allowed to set editing privileges. Note that this only affects the front-end setting; if your users have access to your site's dashboard to create wikis, they can change the editing setting there. ![Wiki Privileges](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki-1236-privileges.png) That is it for settings, honestly we are set to go!

### The Wikis

In the admin you can find a list of already created Wikis, if you have none yet then of course it would be empty for now but I'm sure it will not take long for your to fill it up. Go to _Wikis > Wikis_ to see the list. ![Wikis - Wikis menu](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wikis-Wikis-menu.png) As you can see from the screenshot, when hovering over an item you get further options to edit, quick edit, trash and view. Those are standard WordPress standard features so we won't go over them again. :-) ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki691.jpg "Editng a wiki")

### Adding A Wiki

You can either click on Add Wiki from the page just mentioned or directly from the Wikis Menu: Adding a new wiki is as simple as going to _Wikis > Add Wiki_. ![Wiki - Add New Wiki menu](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Add-New-Wiki-menu.png) You'll see a number of fields and options for creating new wikis. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki711.jpg "Creating a new wiki") You should be use to this part by now, its all WordPress baby! :-)

#### Here's a quick overview of the Wiki Editor inside the dashboard

##### Discussion

Just like WordPress, do you want to allow comments? This allows your users to discuss wiki articles. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki631.jpg "Discussion module")

##### Wiki Privileges

Wiki privileges are about who you want to be able to edit your wikis. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki641.jpg "Wiki privileges") There are 4 options:

1.  _Anyone_ – Regardless of whether they are registered or not. (front end editor)
2.  _Network Users_ – Anyone within your WordPress Multisite installation if enabled (front end editor)
3.  _Sites Users_ – Only people with a role on the given website. (front end editor)
4.  _**Users who can edit posts**_ – This restricts the permissions to only those with a role which would permit them to edit a normal WordPress post. (front end editor and advanced editor)

Not sure about roles? No worries, check out our article [here](https://premium.wpmudev.org/manuals/introduction-to-super-admin-user/).

##### Wiki E-mail Notifications

This allows people to subscribe for notifications of any changes to a given wiki article. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki642.jpg "Email notification options")

##### Author

Allows you to change who the author is. (Yup another standard WordPress feature built right in!). ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki651.jpg "Changing the author")

##### Publish module

Lets you select its status, if its public or not and when the article should be published. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki611.jpg "Publsh module")  

##### Wiki Categories

Just add and check which categories are relevant to the the particular wiki article you are writing or editing. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki621.jpg "Wiki category")  

##### Wiki Tags

Add the relevant tags for your wiki or select tags that have been used previously. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki661.jpg "Wiki tags")

##### Attributes

You can select whether the article is a child of another published previously. You can also set the order. ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki671.jpg "Wiki attributes")

##### Featured Image

Just like WordPress posts you can also set a featured image. (How this displays is down to your theme) ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki681.jpg "Featured image")

### Wiki Categories

Wiki categories are very similar to post categories. You can manage and edit wiki categories from _Wiki > Wiki Categories_. ![Wiki - Wiki Categories menu](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Wiki-Categories-menu.png) Just like all the other sections so far these should be real familiar to you (They exist in normal posts). ![](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki702.jpg "Editing a category") In here you can edit existing categories for the Wiki as well as add new ones: You can add a full category name, slug and description in addition to setting a category as a parent or a child of another category. When done just click the **Add New Wiki Category** button [![Wiki Categories - Add New](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Categories-%E2%80%B9-CowPat-%E2%80%94-WordPress-2.jpg "Wiki Categories - Add New")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Categories-%E2%80%B9-CowPat-%E2%80%94-WordPress-2.jpg)

### Wiki Tags

Very similar to the category section, except for tags, you can manage and edit wiki tags from _Wiki --> Wiki Tags_. ![Wiki - Wiki Tags menu](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Wiki-Tags-menu.png) You can add, edit and view existing tags as well as popular tags: [![Wiki Tags - Index Page](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Tags-%E2%80%B9-CowPat-Net-%E2%80%94-2.jpg "Wiki Tags - Index Page")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Tags-%E2%80%B9-CowPat-Net-%E2%80%94-2.jpg) As well as view popular tags: [![Wiki Tags - Popular tags](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Tags-%E2%80%B9-CowPat-Net-%E2%80%94-3.jpg "Wiki Tags - Popular tags")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Wiki-Tags-%E2%80%B9-CowPat-Net-%E2%80%94-3.jpg)

### The Front End Wiki Editor

This was the test Wiki article I made earlier, its simple nothing complex but hey you could be adding images or anything you need really. Let's go through an overview of the front-end editor

##### Page

This is of course the main page content you created. [![Test wiki - Front of Wiki Article](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net.jpg "Test wiki - Front of Wiki Article")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net.jpg)

##### The Discussion Tab

This will only show if you enable comments on this specific wiki article. This utilises the WordPress comments system to enable discussions so all those same rules apply here too. [![Test wiki - Discussion Top](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-1.jpg "Test wiki - Discussion Top")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-1.jpg)

##### The Discussion Form

The discussion form uses the WordPress comment form. [![Test wiki - Discussion Bottom](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-2.jpg "Test wiki - Discussion Bottom")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-2.jpg)

##### History tab

The History tab allows you to see the revisions and also compare them just like in a wiki normally. [![Test wiki - History Top](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-4.jpg "Test wiki - History Top")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-4.jpg) As you can see, you are able to restore or compare versions so that changes maybe reverted later. [![Test wiki - History Bottom](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-3.jpg "Test wiki - History Bottom")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-3.jpg)

##### Edit Tab

Clicking on Edit allows you to edit the wiki article on the front end including options of who can edit it, whether or not email notifications are enabled along with the main body, category and tags. [![Test wiki - Edit Wiki Top](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-5.jpg "Test wiki - Edit Wiki Top")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-5.jpg) Here's other options you'll see in Edit mode. [![Test wiki - Edit Wiki Bottom](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-6.jpg "Test wiki - Edit Wiki Bottom")](https://premium.wpmudev.org/wp-content/uploads/2011/02/Test-wiki-CowPat-Net-6.jpg)

##### Advanced tab

Clicking on the Advanced tab takes you directly to the admin area where you can edit the wiki inside your dashboard.

##### Create New Tab

Clicking on Create New allows you to create a wiki article from the front end.

### Widgets

There are four wiki widgets you can add by going to _Appearance > Widgets_: The Wiki widget will display all your wikis according to your settings. ![Wiki Widget](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki-widget-wiki.png) The Wiki Categories widget displays a list of all active wiki categories (categories with no wikis in them yet will not display). ![Wiki Widget Category](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki-widget-wiki-categories.png) The Wiki Tags widget simply displays a list of tags used in your wikis. ![Wiki Widget Tags](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki-widget-wiki-tags.png) The Wiki Tag Cloud widget will display wiki tags in the ever-popular cloud format.

### ![Wiki Widget Cloud](https://premium.wpmudev.org/wp-content/uploads/2011/02/wiki-widget-wiki-tag-cloud.png)

### Examples anyone?

Here are some excellent examples of people using our Wiki plugin

*   [http://hitchhikersguide.teatra.de/guide/history-of-tea/](http://hitchhikersguide.teatra.de/guide/history-of-tea/ "Hitch Hikers Guide To Tea")
*   [http://romae.org/romanhistory/](http://romae.org/romanhistory/ "Roman History")

You can find those members right here:

*   [https://premium.wpmudev.org/forums/topic/wiki-showcase-show-off-your-sites-using-the-wiki-plugin](https://premium.wpmudev.org/forums/topic/wiki-showcase-show-off-your-sites-using-the-wiki-plugin "Show Off You Wiki Sites!")

### Need help?

As always, jump on [the forums](https://premium.wpmudev.org/forums/) start a new thread for you questions or issues and one of our support guys or gals will be right along! :)