To upgrade your NodeBB, please follow the upgrade steps provided in [the upgrade documentation](https://docs.nodebb.org/en/latest/upgrading/index.html).

This page is now outdated, please see our releases page for milstone information: https://github.com/NodeBB/NodeBB/releases

## Version History / Release Notes

### 0.9.0

* Two new languages: **Galician** and **Slovenian**
* [Better multi-tab handling of chats, other assorted UI fixes](https://github.com/NodeBB/NodeBB/issues/3623)
    * Also [this](https://github.com/NodeBB/NodeBB/issues/3673)
* [`GET` routes for accessing certain resources via their id](https://github.com/NodeBB/NodeBB/issues/3631)
* [Customisable email templates](https://github.com/NodeBB/NodeBB/issues/2183)
* [Ability to merge SSO logins/accounts, and showing SSO associations on user profile](https://github.com/NodeBB/NodeBB/issues/537)
* [Removed dependency on imagemagick, in favour of jimp](https://github.com/NodeBB/NodeBB/issues/3639)
* [`action:email.send` now `filter:email.send`](https://github.com/NodeBB/NodeBB/issues/3644)
* [Admins can now configure the page title bar layout](https://github.com/NodeBB/NodeBB/issues/3547)
* [Meta info for a post, if linked, shows proper post data instead of OP](https://github.com/NodeBB/NodeBB/issues/3461)
* [Many fixes to infinite scrolling](https://github.com/NodeBB/NodeBB/issues/3677)
    * Also [this](https://github.com/NodeBB/NodeBB/issues/3705)
* [Added a warning if a reply is requested for a topic older than x days](https://github.com/NodeBB/NodeBB/issues/3693)
* [A guest with a different language override will no longer register to see everything in English](https://github.com/NodeBB/NodeBB/issues/3690)
* [Certain user management actions now require a password](https://github.com/NodeBB/NodeBB/issues/1637)
* [Flagging enhancements](https://github.com/NodeBB/NodeBB/issues/3107)
* [Better support for apple touch icons or other mobile touch icons](https://github.com/NodeBB/NodeBB/issues/3668)
* [Gravatar dependency removed from core](https://github.com/NodeBB/NodeBB/issues/3103)
* New account profile pages design

### 0.8.2

* [User join requests now send a notification to the owners](https://github.com/NodeBB/NodeBB/issues/3578)
* [New hook `filter:group.create`](https://github.com/NodeBB/NodeBB/issues/3583)
* [Fixed bug where admins weren't actually owners of the administrative group](https://github.com/NodeBB/NodeBB/issues/3469)
* [Ability to remove uploaded avatar](https://github.com/NodeBB/NodeBB/issues/3458)
* [Standardised presence/placement of breadcrumbs on all pages](https://github.com/NodeBB/NodeBB/issues/3475)
* [Added hooks for ownership changes for groups](https://github.com/NodeBB/NodeBB/issues/3592)
* [Added maximum length for chat](https://github.com/NodeBB/NodeBB/issues/3595)
* [UI fixes for chat](https://github.com/NodeBB/NodeBB/issues/2427)
* [Admins can now disable username changing](https://github.com/NodeBB/NodeBB/issues/3585)
* [Post purging now separate from editing](https://github.com/NodeBB/NodeBB/issues/2330)
* [Ability to reset a picked skin](https://github.com/NodeBB/NodeBB/issues/3622)

### 0.8.1

* [Default registration confirmation expiry time increased](https://github.com/NodeBB/NodeBB/issues/3510)
* [Ability to delete site logo](https://github.com/NodeBB/NodeBB/issues/3540)

### 0.8.0

* **New Language!** [Kinyarwanda (rw)](https://github.com/NodeBB/NodeBB/issues/3497)
* [Updates to subcategory logic to work better with multiple levels](https://github.com/NodeBB/NodeBB/issues/3447)
* [A `From` value can be set for emails coming from NodeBB](https://github.com/NodeBB/NodeBB/issues/3427)
* [Approved user registrations will mark the notification as read for other administrators now](https://github.com/NodeBB/NodeBB/issues/3456)
* [Widget titles can now be localised](https://github.com/NodeBB/NodeBB/issues/3381)
* [Call the active composer plugin for performing reply actions](https://github.com/NodeBB/NodeBB/issues/3468)
* [Better page titles](https://github.com/NodeBB/NodeBB/issues/3481)

### 0.7.3

* New Language: Kinyarwanda (rw)
    * [Speak Kinyarwanda? Help us translate!](https://www.transifex.com/nodebb/nodebb/language/rw/)
* [Some javascript libraries that were requesting non-minified versions are now requesting minified versions](https://github.com/NodeBB/NodeBB/issues/3446)
* [Better IE9 support](https://github.com/NodeBB/NodeBB/issues/3430)
* [Favicons now work better on subfolder installations](https://github.com/NodeBB/NodeBB/issues/3302)
* [Site logos now show up in maintenance mode](https://github.com/NodeBB/NodeBB/issues/3389)

### 0.7.2

* [Category Descriptions are now parsed like posts](https://github.com/NodeBB/NodeBB/issues/3209)
* [Languages can be set on-the-fly via a query parameter, that overrides the user or system setting, temporarily](https://github.com/NodeBB/NodeBB/issues/3352)
* [Better chat UX with using NodeBB with multiple tabs](https://github.com/NodeBB/NodeBB/issues/3359)

For a full list of issues for this milestone see https://github.com/NodeBB/NodeBB/issues?q=is%3Aissue+milestone%3A0.7.2+is%3Aclosed

### 0.7.1

* [Added a pre-initialisation hook for plugins to use](https://github.com/NodeBB/NodeBB/issues/2105)
* [User's "last online" metric is updated if they make a new post](https://github.com/NodeBB/NodeBB/issues/3147)
* [Sped up groups and groups searching performance when a large number of groups is present](https://github.com/NodeBB/NodeBB/issues/3036)
* [If no emailer or search plugin is installed, a helpful tooltip is now present](https://github.com/NodeBB/NodeBB/issues/2769)
* [You can now click "Accept All" in groups' member management pages to accept all pending members](https://github.com/NodeBB/NodeBB/issues/3130)
* [Added option to allow guests to search for users](https://github.com/NodeBB/NodeBB/issues/3240)
* [Added pagination to `/groups`](https://github.com/NodeBB/NodeBB/issues/3170)
* [Added option to disable post deletion](https://github.com/NodeBB/NodeBB/issues/3255)
* [Admins can now see ban/delete user on user profile pages](https://github.com/NodeBB/NodeBB/issues/3258)
* [Added registration queue functionality](https://github.com/NodeBB/NodeBB/issues/1306)
    * [Also #2638](https://github.com/NodeBB/NodeBB/issues/2638)
    * [and #3271](https://github.com/NodeBB/NodeBB/issues/3271)
* [Ability to search users by group](https://github.com/NodeBB/NodeBB/issues/2605)
* [Moved the composer out into its own plugin](https://github.com/NodeBB/NodeBB/issues/3288)
* [Made NodeBB dependency requirements tougher -- if a package is out of date, NodeBB will now refuse to start](https://github.com/NodeBB/NodeBB/issues/3303)
* [Teasers can now be customised to show OP instead of the last reply](https://github.com/NodeBB/NodeBB/issues/3311)
* [Added "User Map" page to see who is browsing where](https://github.com/NodeBB/NodeBB/issues/3039)
* [Ability to invite users to groups](https://github.com/NodeBB/NodeBB/issues/2811)
* [Ability to specify a parent category immediately on category creation](https://github.com/NodeBB/NodeBB/issues/2820)
* [SSO Plugins can now specify where to send users after sign in is complete](https://github.com/NodeBB/NodeBB/pull/3283) (c/o [@APXEOLOG](github.com/APXEOLOG))

For a full list of issues for this milestone see https://github.com/NodeBB/NodeBB/issues?q=is%3Aissue+milestone%3A0.7.1+is%3Aclosed

### 0.7.0

* [Navigation panel can now be customised](https://github.com/NodeBB/NodeBB/issues/1481)
* [Clicking a user's avatar in the notifications dropdown takes you to their profile now](https://github.com/NodeBB/NodeBB/issues/1638)
* [Better mobile composer compatibility](https://github.com/NodeBB/NodeBB/issues/1642)
* [New widget: Suggested Topics](https://github.com/NodeBB/NodeBB/issues/1973)
* [The homepage route can now be set to a different page (e.g. `/recent`, `/unread`)](https://github.com/NodeBB/NodeBB/issues/2002)
* [Config option added to limit post editing after an arbitrary time limit](https://github.com/NodeBB/NodeBB/issues/2247)
* [Better flags sorting in admin interface](https://github.com/NodeBB/NodeBB/issues/2267)
* [Topics can now be posted as locked](https://github.com/NodeBB/NodeBB/issues/2309)
* [Use of the NodeBB Package Manager to populate the plugins list](https://github.com/NodeBB/NodeBB/issues/2438)
* [When creating a new post, you are sent to that post](https://github.com/NodeBB/NodeBB/issues/2634)
* [Better category administration interface](https://github.com/NodeBB/NodeBB/issues/2463)
* [OP now has a limited set of extra privileges pertaining to his post/topic](https://github.com/NodeBB/NodeBB/issues/2515)
* [Plugin authors can now include entire directories for CSS/LESS](https://github.com/NodeBB/NodeBB/issues/2593)
* [Login via username can be disabled](https://github.com/NodeBB/NodeBB/issues/2618)
* [Tags' character limit enforced on client-side as well as server-side](https://github.com/NodeBB/NodeBB/issues/2639)
* [Ability to resent account activation email from ACP](https://github.com/NodeBB/NodeBB/issues/2640)
* [Integration with Mandrill emailer plugin to allow reply-by-email](https://github.com/NodeBB/NodeBB/issues/2652)
* [New route in user profile to see that user's posts](https://github.com/NodeBB/NodeBB/issues/2686)
* [Ability for group owners to kick group members](https://github.com/NodeBB/NodeBB/issues/2692)
* [New interface for handling of category privileges](https://github.com/NodeBB/NodeBB/issues/2695)
* [ACP: uploading incorrect image filetypes will show a better error now](https://github.com/NodeBB/NodeBB/issues/2733)
* [Composer formatting toolbar is no longer hard-coded and can be extended by plugins](https://github.com/NodeBB/NodeBB/issues/2743)
* [Plugins can now be re-ordered to change their execution order](https://github.com/NodeBB/NodeBB/issues/2749)
* [Basic rewards integration](https://github.com/NodeBB/NodeBB/issues/2751)
* [Changed the handling of read/unread notifications in the drop down menu](https://github.com/NodeBB/NodeBB/issues/2772)
* [Plugins can now override the local login strategy to utilise alternative processing for received username/password](https://github.com/NodeBB/NodeBB/issues/2806)
* [Ability to create a new topic from the Recent Posts page](https://github.com/NodeBB/NodeBB/issues/2850)
* [Added password expiry controls so that a password security policy can be put into place if desired](https://github.com/NodeBB/NodeBB/issues/2891)
* [Post previews on the home page now show posts from subcategories as well](https://github.com/NodeBB/NodeBB/issues/2886)
* [Removed reputation thresholds system](https://github.com/NodeBB/NodeBB/issues/2904)
* [The posts list in a user's profile is now paginated](https://github.com/NodeBB/NodeBB/issues/3038)
* [Web Installer](https://github.com/NodeBB/NodeBB/issues/3082)
* Fixed an XSS vulnerability (Exposed via bundled Markdown plugin) that would allow specially crafted links to execute arbitrary javascript (CVE-2015-3296)

### 0.6.1

* [Ability to disable public group creation](https://github.com/NodeBB/NodeBB/issues/2700)
* ["Maximum post length" is now definable in ACP](https://github.com/NodeBB/NodeBB/issues/2685)
* [Ability to clear sitemap cache on-demand](https://github.com/NodeBB/NodeBB/issues/2677)
* [For devs -- Settings version 2 now supports multi-select inputs](https://github.com/NodeBB/NodeBB/issues/2657)
* [For devs -- Groups are now equipped with slugs, for easier referencing](https://github.com/NodeBB/NodeBB/issues/2626)
* [Group updates will call a new plugin hook](https://github.com/NodeBB/NodeBB/issues/2609)
* [Upgraded several static pages to utilise new breadcrumb system](https://github.com/NodeBB/NodeBB/issues/2597)
* [Introduced concept of user-created and private groups](https://github.com/NodeBB/NodeBB/issues/2588)
* [Template helpers are available on the client-side as well as server-side, now](https://github.com/NodeBB/NodeBB/issues/2583)
* [For devs -- Plugins now only need to report their `name`, `description`, and `homepage`](https://github.com/NodeBB/NodeBB/issues/2578)
* [Guests are now allowed to specify a handle when posting](https://github.com/NodeBB/NodeBB/issues/2569)
* [Moderators are now notified when a flag is made in a category they moderate](https://github.com/NodeBB/NodeBB/issues/2533)
* [Socket.io transports can now be specified in the ACP](https://github.com/NodeBB/NodeBB/issues/2532)
* [IP Addresses now recorded for event logging](https://github.com/NodeBB/NodeBB/issues/2518)
* [Introduce new ways to sort a topic's posts](https://github.com/NodeBB/NodeBB/issues/1917)
* [Groups can now *actually* be mentioned](https://github.com/NodeBB/NodeBB/issues/1331)
* Fixed a regression caused by `connect-mongo` and `mongodb` versions not being locked down ([6858a250c96c6cf757fde2fd2f06bf30fb0fe647](https://github.com/NodeBB/NodeBB/commit/6858a250c96c6cf757fde2fd2f06bf30fb0fe647))
* Fixed an XSS vulnerability (Exposed via bundled Markdown plugin) that would allow specially crafted links to execute arbitrary javascript (CVE-2015-3296)
* Various other bug fixes

### 0.6.0

* New Language: Bengali (bn), Greek (el)
* [Better error messages shown to users when attempting to chat without a confirmed email](https://github.com/NodeBB/NodeBB/issues/2531)
* [`post.move` filter](https://github.com/NodeBB/NodeBB/issues/2522)
* [NodeBB won't crash when errors are present in a plugins's `plugin.json` file](https://github.com/NodeBB/NodeBB/issues/2512)
* [IP tracking per post](https://github.com/NodeBB/NodeBB/issues/2498)
* [Ability to bind to a unix domain socket](https://github.com/NodeBB/NodeBB/issues/2497)
* [Timestamp in topics with no posts are now clickable](https://github.com/NodeBB/NodeBB/issues/2494)
* [User search via IP address](https://github.com/NodeBB/NodeBB/issues/2491)
* [Better cache expiry for developers](https://github.com/NodeBB/NodeBB/issues/2478)
* [404 Not Found page will tell you what page was not found](https://github.com/NodeBB/NodeBB/issues/2477)
* [Update to socket.io 1.x](https://github.com/NodeBB/NodeBB/issues/2473)
* [RSS feed for user's topics](https://github.com/NodeBB/NodeBB/issues/2538)
* [Ability to track IP per post](https://github.com/NodeBB/NodeBB/issues/2498)
* [Search users by IP](https://github.com/NodeBB/NodeBB/issues/2491)
* [Search users by email](https://github.com/NodeBB/NodeBB/issues/2440)
* [Allow binding to unix domain socket](https://github.com/NodeBB/NodeBB/issues/2497)
* [Better messaging when sending chat message if email is not confirmed](https://github.com/NodeBB/NodeBB/issues/2531)
* [Do not steal focus from composer if chat message arrives](https://github.com/NodeBB/NodeBB/issues/2530)
* [Deprecate websocketAdress](https://github.com/NodeBB/NodeBB/issues/2529)
* [New hook for post move](https://github.com/NodeBB/NodeBB/issues/2522)
* [No replies should link to topic](https://github.com/NodeBB/NodeBB/issues/2494)
* [Show email confirm alert](https://github.com/NodeBB/NodeBB/issues/2481)
* [Group page privilege fix](https://github.com/NodeBB/NodeBB/issues/2480)
* [404 page should show what URL was not found](https://github.com/NodeBB/NodeBB/issues/2477)
* [Keep users that are subscibed to digests in sorted sets](https://github.com/NodeBB/NodeBB/issues/2476)
* [Log errors in loader.js](https://github.com/NodeBB/NodeBB/issues/2472)
* [Ability to see # of flags against a user, ability to reset flags](https://github.com/NodeBB/NodeBB/issues/2458)
* [Save rendered custom css instead of doing on every renderHeader](https://github.com/NodeBB/NodeBB/issues/2451)
* [Ability to clear advanced logs](https://github.com/NodeBB/NodeBB/issues/2446)
* [In-Topic searching tweaks](https://github.com/NodeBB/NodeBB/issues/2442)
* [Ability to prevent links and/or images in signatures](https://github.com/NodeBB/NodeBB/issues/2441)
* [Update to less 2.0](https://github.com/NodeBB/NodeBB/issues/2419)
* [./nodebb reset displays options](https://github.com/NodeBB/NodeBB/issues/2415)
* [If ToS is set create a /tos route as well](https://github.com/NodeBB/NodeBB/issues/2400)
* [Ability to delete tags from manage/tags](https://github.com/NodeBB/NodeBB/issues/2379)
* [Use package manager for suggestions](https://github.com/NodeBB/NodeBB/issues/2363)
* [Track user's topics in a category](https://github.com/NodeBB/NodeBB/issues/2355)
* [Bundle nodebb-plugin-spam-be-gone with nodebb](https://github.com/NodeBB/NodeBB/issues/2332)
* [Ability to send password reset email from ACP](https://github.com/NodeBB/NodeBB/issues/2315)
* [Show plugin versions in plugin list](https://github.com/NodeBB/NodeBB/issues/2111)
* [Ability to update plugins from ACP](https://github.com/NodeBB/NodeBB/issues/2110)
* Various relative path fixes
* Various bug fixes & performance improvements

For a full list of issues for this milestone see https://github.com/NodeBB/NodeBB/issues?page=6&q=milestone%3A0.6.0+is%3Aclosed

### 0.5.3

* Bugfixes and usability fixes
* [Sitemap now i18n compatible](https://github.com/NodeBB/NodeBB/issues/2287)
* [New Responsible Disclosure instructions](https://github.com/NodeBB/NodeBB/issues/2280)
* [Uploaded files can be made private (registered users only)](https://github.com/NodeBB/NodeBB/issues/2295)
* [Administrators always have access to all categories, even if the Group Permissions don't allow it](https://github.com/NodeBB/NodeBB/issues/2279)

### 0.5.2

**Note**: v0.5.2 contains a security update, all NodeBB owners are encouraged to update as soon as possible.

* [Updates to the new ACP Graph code](https://github.com/NodeBB/NodeBB/issues/2202)
* [Listing of banned users](https://github.com/NodeBB/NodeBB/issues/2133)
* [Ability to read the NodeBB log from the ACP](https://github.com/NodeBB/NodeBB/issues/2175)
* [Multiple tag editing](https://github.com/NodeBB/NodeBB/issues/2223)
* [User emails can be validated via ACP](https://github.com/NodeBB/NodeBB/issues/2213)
* [Full names can now be shown/hidden](https://github.com/NodeBB/NodeBB/issues/2195)
* [A user's profile now shows what groups they belong to](https://github.com/NodeBB/NodeBB/issues/2233)
* [All posts that have been flagged can now be reviewed in the ACP](https://github.com/NodeBB/NodeBB/issues/2132)
* [Better organisation of the `public/uploads` folder](https://github.com/NodeBB/NodeBB/issues/2157)
* [Ability to specify a URL for imgur uploads](https://github.com/NodeBB/NodeBB/issues/2170)
* [Maintenance Mode setting](https://github.com/NodeBB/NodeBB/issues/2099)

### 0.5.1

* [Moved topics/posts send a notification to the owner](https://github.com/NodeBB/NodeBB/issues/1970)
* [Password hashing/comparison no longer blocks the main thread](https://github.com/NodeBB/NodeBB/issues/1976)
* [Avatar size restrictions can now be set via ACP](https://github.com/NodeBB/NodeBB/issues/1974)
* [Notification sent when you gain a new follower](https://github.com/NodeBB/NodeBB/issues/1989)
* [ACP ability to reset an account lockout](https://github.com/NodeBB/NodeBB/issues/1971)
* [`/popular` now can show the most popular posts of all time](https://github.com/NodeBB/NodeBB/issues/1964)
* [Composer category dropdown](https://github.com/NodeBB/NodeBB/issues/1948)
* [Ability to reduce the number of topics returned in `/unread`, `/popular`, and `/recent`](https://github.com/NodeBB/NodeBB/issues/1936)
* [Tag colours!](https://github.com/NodeBB/NodeBB/issues/1995)
* [Clicking on an image in a post will open that image in a new tab](https://github.com/NodeBB/NodeBB/issues/1930)
* [Ability for users to delete/close their accounts](https://github.com/NodeBB/NodeBB/issues/1284)
* [Tag limitations](https://github.com/NodeBB/NodeBB/issues/1996)
* [Ability to ignore categories](https://github.com/NodeBB/NodeBB/issues/1742)
* [Group badges go to the group page](https://github.com/NodeBB/NodeBB/issues/1955)
* [Replying to a topic automatically subscribes you to that topic](https://github.com/NodeBB/NodeBB/issues/1369)
* [ACP ability to set a minimum threshold required for flagging posts](https://github.com/NodeBB/NodeBB/issues/2028)
* [Disabling of downvoting](https://github.com/NodeBB/NodeBB/issues/1934)
* [New "Reload" ability -- re-compiles and re-minifies client-side assets and templates](https://github.com/NodeBB/NodeBB/issues/2011)
* [In-Topic searching](https://github.com/NodeBB/NodeBB/issues/1800)
* [Zero-second restarting](https://github.com/NodeBB/NodeBB/issues/2012)
* [Basic support for subcategories](https://github.com/NodeBB/NodeBB/issues/1299) (also [this](https://github.com/NodeBB/NodeBB/issues/2080))
* [Ability to show more recent chats](https://github.com/NodeBB/NodeBB/issues/2053)
* [Recent Posts in a user's profile can now scroll](https://github.com/NodeBB/NodeBB/issues/2089)
* [Clicking on the confirmation alert when forking a topic will take you to the new topic](https://github.com/NodeBB/NodeBB/issues/2086)
* [Widgets scalability updates](https://github.com/NodeBB/NodeBB/issues/2062)
* [Recent post data is now shown in subcategory object hash](https://github.com/NodeBB/NodeBB/issues/2088)
* [Opening `/chats` route as guest will prompt a login](https://github.com/NodeBB/NodeBB/issues/2096)
* [Ability to load older chats](https://github.com/NodeBB/NodeBB/issues/2052)
* [Searches can now contain the `/` character](https://github.com/NodeBB/NodeBB/issues/2067)
* [Better reloader handling](https://github.com/NodeBB/NodeBB/issues/2108) (also [this](https://github.com/NodeBB/NodeBB/issues/2149))
* [**Multi-Core support via cluster module**](https://github.com/NodeBB/NodeBB/issues/1983)
* [If NodeBB can't find the "templates" directory defined in a theme, it will try `templates/` first before falling back to vanilla](https://github.com/NodeBB/NodeBB/issues/2084)
* [Favouring Redis for session and socket.io pub/sub handing when applicable](https://github.com/NodeBB/NodeBB/issues/2097)
* [Ability to be notified via email when a new chat message is received](https://github.com/NodeBB/NodeBB/issues/2098)
* [CSRF is now only included on pages that do POSTs](https://github.com/NodeBB/NodeBB/issues/2082)
* [Remote pictures can be linked to as an avatar](https://github.com/NodeBB/NodeBB/issues/1935)
* [Cold load performance upgrades](https://github.com/NodeBB/NodeBB/issues/2164)
* [Sending of chat messages will no longer make a sound](https://github.com/NodeBB/NodeBB/issues/1959)
* [If custom css is not defined but used, NodeBB no longer crashes](https://github.com/NodeBB/NodeBB/issues/2152)
* [Entering a topic requiring a login will return you there afterwards](https://github.com/NodeBB/NodeBB/issues/2087)
* [Better log rotation](https://github.com/NodeBB/NodeBB/issues/2185)

### 0.5.0

* **New Languages** - Korean (ko), Romanian (ro)
* [Privilege system expanded to allow groups and finer-grained controls](https://github.com/NodeBB/NodeBB/issues/933)
* [Privilege system optimizations](https://github.com/NodeBB/NodeBB/issues/1518)
* ["Guests" are now a system group](https://github.com/NodeBB/NodeBB/issues/1282)
* [Install process no longer needs to ask for port usage](https://github.com/NodeBB/NodeBB/issues/1552) -- will infer from given arugments
* [Tagging system](https://github.com/NodeBB/NodeBB/issues/1556)
* ~~[Groups can now be mentioned](https://github.com/NodeBB/NodeBB/issues/1331)~~
* [Groups have their own pages](https://github.com/NodeBB/NodeBB/issues/1563)
* [Themes can now overwrite the home page route](https://github.com/NodeBB/NodeBB/issues/1586)
* [Custom CSS is now minified as well](https://github.com/NodeBB/NodeBB/issues/1476)
* [Plugins can now specify compatibility versions](https://github.com/NodeBB/NodeBB/issues/1437)
* [Development mode provides source map](https://github.com/NodeBB/NodeBB/issues/1609)
* [Verification email can be resent](https://github.com/NodeBB/NodeBB/issues/1635)
* [New hook for image post-processing](https://github.com/NodeBB/NodeBB/issues/1463)
* [Custom Javascript (like custom CSS)](https://github.com/NodeBB/NodeBB/issues/1641)
* [Ability to purge posts](https://github.com/NodeBB/NodeBB/issues/1281)
* [Enhancements to group details modal](https://github.com/NodeBB/NodeBB/issues/1678)
* [Usability enhancements to Users page in ACP](https://github.com/NodeBB/NodeBB/issues/1311)
* [Notifications system can hold more than just `text` now](https://github.com/NodeBB/NodeBB/issues/1720)
* [Composer live preview instead of tabbed interface](https://github.com/NodeBB/NodeBB/issues/1717) ([Addendum](https://github.com/NodeBB/NodeBB/issues/1719))
* [Paginator buttons can now take you to the top and bottom of the topic, not just page by page](https://github.com/NodeBB/NodeBB/issues/1730)
* [Emails are now translatable](https://github.com/NodeBB/NodeBB/issues/1759)
* [Express 4.0 compatibility](https://github.com/NodeBB/NodeBB/issues/1378)
* [Plugin `scripts` can be a directory now](https://github.com/NodeBB/NodeBB/issues/1729)
* [A special composer is sent to mobile clients](https://github.com/NodeBB/NodeBB/issues/1657)
* [A dedicated route/page for chats](https://github.com/NodeBB/NodeBB/issues/1788)
* [Widgets are now loaded with the rest of the page, not after. SEO++](https://github.com/NodeBB/NodeBB/issues/1428)
* [Revision to email behaviour, daily digests will be sent out for all subscribed users even if they have no new notifications](https://github.com/NodeBB/NodeBB/issues/1813)
* [Topic post sorting](https://github.com/NodeBB/NodeBB/issues/450)
* [Group name changing](https://github.com/NodeBB/NodeBB/issues/1883)
* [Ability to not show the site title, even if defined](https://github.com/NodeBB/NodeBB/issues/1519)
* [A new type of hook: `static`](https://github.com/NodeBB/NodeBB/issues/1812)
* [Optimising the minification step when NodeBB starts](https://github.com/NodeBB/NodeBB/issues/1910)
* [Reducing duplicates in notifications, esp. involving plugins](https://github.com/NodeBB/NodeBB/issues/1375)
* [Allowing admins to change the domain that web sockets are sent to/from](https://github.com/NodeBB/NodeBB/issues/1916)
* [Plugin page now shows "For more information" link for all plugins, not just installed ones](https://github.com/NodeBB/NodeBB/issues/1926)
* [User.getUsersData can now be modified via hook](https://github.com/NodeBB/NodeBB/issues/1939)
* [Recent Searches Widget](https://github.com/NodeBB/NodeBB/issues/1853)
* [NodeBB Setup will no longer overwrite the active theme](https://github.com/NodeBB/NodeBB/issues/1956)
* [Ability to send a test email](https://github.com/NodeBB/NodeBB/issues/1837)
* [NodeBB now pinnable to Windows 8/Phone](https://github.com/NodeBB/NodeBB/issues/1633)
* [Link to registration now present in login page](https://github.com/NodeBB/NodeBB/issues/1627)
* [Chat message notifications now appear in the chat dropdown](https://github.com/NodeBB/NodeBB/issues/1674)
* [Account confirmation emails can be resent](https://github.com/NodeBB/NodeBB/issues/1694)

### 0.4.3

This release is a security update that addresses an issue affecting all 0.4.x versions of NodeBB. Administrators are advised to update as soon as possible.

* [Custom content can be added to the post composer's "Help" tab](https://github.com/designcreateplay/NodeBB/issues/1149)
* [Account locking after configurable # of unsuccessful login attemps](https://github.com/designcreateplay/NodeBB/issues/1453)
* [Multiple flags auto-ban a user](https://github.com/designcreateplay/NodeBB/issues/1483)
* [Better handling of access to pages that require login](https://github.com/designcreateplay/NodeBB/issues/1495)
* [Daily digest emails now opt-in instead of opt-out](https://github.com/designcreateplay/NodeBB/issues/1499)
* [Tweaked avatar resizing](https://github.com/designcreateplay/NodeBB/issues/1515)

### 0.4.2
* **New Languages** - American English (en_US), Japanese (jp), Lithuanian (lt), Malay (ms)
* [Better Groups handling and integration with Mentions plugin](https://github.com/designcreateplay/NodeBB/issues/1331)
* [User selectable languages](https://github.com/designcreateplay/NodeBB/issues/1013)
* Better robot detection for registration via Project Honey Pot plugin
* [Updating a theme's `package.json` no longer requires the theme to be re-activated](https://github.com/designcreateplay/NodeBB/issues/907)
* [Languages can be selected by individual users](https://github.com/designcreateplay/NodeBB/issues/1013)
* ["Username is typing" in chat window](https://github.com/designcreateplay/NodeBB/issues/1139)
* [Email Digests](https://github.com/designcreateplay/NodeBB/issues/1249)
* [Ability for plugins to use the sounds subsystem](https://github.com/designcreateplay/NodeBB/issues/1270)
* [NodeBB won't automatically restart every time a plugin or theme is activated now](https://github.com/designcreateplay/NodeBB/issues/1351)
* [Duplicate username handling](https://github.com/designcreateplay/NodeBB/issues/1372)
* [LevelDB Support](https://github.com/designcreateplay/NodeBB/issues/1373)
* [Ability to select multiple topics to move/delete/etc](https://github.com/designcreateplay/NodeBB/issues/1398)
* [Guest posting](https://github.com/designcreateplay/NodeBB/issues/1410) [problems resolved](https://github.com/designcreateplay/NodeBB/issues/1412)
* [.getTeaser() endpoint](https://github.com/designcreateplay/NodeBB/issues/1422)
* [Plugins can now also be installed/removed directly from the ACP](https://github.com/designcreateplay/NodeBB/issues/1426)
* [Gravatar Fallbacks](https://github.com/designcreateplay/NodeBB/issues/1432)
* [When you create a new topic, you will be sent there](https://github.com/designcreateplay/NodeBB/issues/1439)
* [Modals can now be resized](https://github.com/designcreateplay/NodeBB/issues/1472)

### v0.4.1

* **New Languages** - Estonian (et), and just for fun, Pirate English (en@pirate)
* [Scrolling up will show a "Loading more Posts" indicator](https://github.com/designcreateplay/NodeBB/issues/1186)
* [Widget](https://github.com/designcreateplay/NodeBB/issues/1304) [system](https://github.com/designcreateplay/NodeBB/issues/1312) [fixes](https://github.com/designcreateplay/NodeBB/issues/1313)
* [Tweaks to how "Reply" and "Quote" buttons work](https://github.com/designcreateplay/NodeBB/issues/1316)
* [`./nodebb reset` fleshed out into four separate commands: `plugins`, `themes`, `widgets`, or `all`](https://github.com/designcreateplay/NodeBB/issues/1317)
* [A user's profile now contains a list of topics they have created](https://github.com/designcreateplay/NodeBB/issues/1318)
* [Log files now always contained in `./logs`](https://github.com/designcreateplay/NodeBB/issues/1321)
* [Fixed issue where a newly rendered post's options were reflective of the poster, and not of the viewer](https://github.com/designcreateplay/NodeBB/issues/1322)
* [Fixed issue where the Bootswatch list wouldn't load if behind HTTPS](https://github.com/designcreateplay/NodeBB/issues/1325)
* [Faster restarts](https://github.com/designcreateplay/NodeBB/issues/1328)
* [Social Media share of the homepage should default to the forum brand first](https://github.com/designcreateplay/NodeBB/issues/1334)
* [Fixed the user search page](https://github.com/designcreateplay/NodeBB/issues/1335)
* [Username mentions less buggy](https://github.com/designcreateplay/NodeBB/issues/1339)
* [SVGs now supported for category pictures](https://github.com/designcreateplay/NodeBB/pull/1344)
* [When a user is deleted, they will also be immediately logged out](https://github.com/designcreateplay/NodeBB/issues/1346)
* [Better options for marking "unread" messages as read](https://github.com/designcreateplay/NodeBB/issues/1353)
* [Fixed broken Themes page if widget-essentials is not enabled](https://github.com/designcreateplay/NodeBB/issues/1358)

### v0.4.0 ([Notes](http://community.nodebb.org/topic/865/gotchas-for-v0-4-0))

* **New Languages** - Polish (pl), Dutch (nl), Thai (th), Sardinian (sc), Persian (fa_IR)
* [Plugins can now use LESS stylesheets. Developers are encouraged to use LESS instead of CSS.](https://github.com/designcreateplay/NodeBB/issues/1168)
* [Daily Digest emails](https://github.com/designcreateplay/NodeBB/issues/326) - Sent *only* if you have unread notifications
* [User Deletion](https://github.com/designcreateplay/NodeBB/issues/746)
* [Notifications Dropdown now shows user avatars](https://github.com/designcreateplay/NodeBB/issues/852)
* Search subsystem modularified (see `nodebb-plugin-dbsearch`)
* [Better SEO metadata](https://github.com/designcreateplay/NodeBB/issues/1027)
* [Administrators can change user passwords](https://github.com/designcreateplay/NodeBB/issues/1044)
* [Tracking of IP Addresses](https://github.com/designcreateplay/NodeBB/issues/1045)
* Widgets system for inclusion on non-standard elements (text/html snippets, etc)
* [Sounds are played when notifications are received, and when chat messages are sent and received](https://github.com/designcreateplay/NodeBB/issues/1131)
* [The "Recent Replies" block should update automatically when new posts arrive](https://github.com/designcreateplay/NodeBB/issues/1138)
* [Users can now log in via an email address](https://github.com/designcreateplay/NodeBB/issues/1175)
* [Chat modal now contains user status](https://github.com/designcreateplay/NodeBB/issues/1229)
* [Better avatar cropping](https://github.com/designcreateplay/NodeBB/issues/1240)
* [Notifications when posts are upvoted or favourited](https://github.com/designcreateplay/NodeBB/issues/1184)

### v0.3.2

* **New Languages** - Swedish (sv), Russian (ru), Italian (it), and Hebrew (he)
* [Flagging a post now requires a confirmation step](https://github.com/designcreateplay/NodeBB/issues/939)
* [Post composer UI enhancements](https://github.com/designcreateplay/NodeBB/issues/943)
* [Administrators can now see "invisible" users](https://github.com/designcreateplay/NodeBB/issues/929)
* [**Upvoting and Downvoting**](https://github.com/designcreateplay/NodeBB/issues/955)
* [**Moderators**](https://github.com/designcreateplay/NodeBB/issues/961)
* [Optional Pagination instead of infinite scrolling](https://github.com/designcreateplay/NodeBB/issues/986)
* [Ability to preview a post before submitting it](https://github.com/designcreateplay/NodeBB/issues/975)
* [Refactoring of the RSS system](https://github.com/designcreateplay/NodeBB/issues/973) (thanks @miksago/@TeamKano!)
* [Better handling of cache busters in non-git environments](https://github.com/designcreateplay/NodeBB/issues/1006)
* [Optional `themes_path` in case your theme is not an npm package](https://github.com/designcreateplay/NodeBB/pull/1020)
* [Warnings when a NodeBB install does not satisfy a plugin's `minver`](https://github.com/designcreateplay/NodeBB/issues/997)
* [Performance enhancements re: Notification pruning](https://github.com/designcreateplay/NodeBB/issues/999)
* [Ability to use a different config file if defined via `--config` flag](https://github.com/designcreateplay/NodeBB/issues/1025)
* Lots of bug fixes!

### v0.3.1

* Traditional Chinese (zh_tw), Slovak (sk), Finnish (fi), Brazilian Portuguese (pt_br), Turkish (tr), Norwegian Bokmål (nb), and Hungarian (hu) languages have been added
* Translations now handled by [Transifex](https://www.transifex.com/projects/p/nodebb/)
* Updates to the plugin system
* UI Fixes for the post composer
* Single sign on packages are their own npm packages now, reducing the size of the main core codebase
* Pagination, for those who really want pages
* Improvements to the mentions engine
* "Remember Me" option when logging in
* Tweaked permission control, users with no write access shouldn't see "Post/Reply" buttons anymore. Those without view permissions shouldn't be able to see hidden forums anymore.
* New User states (Away, Busy, Do Not Disturb)
* Post Flagging

### v0.3.0 ([Notes](http://community.nodebb.org/topic/436/gotchas-for-0-3-0))

* Various security and bug fixes, dataset optimizations
* Revamped Email System (issues [#326](https://github.com/designcreateplay/NodeBB/issues/326), [#335](https://github.com/designcreateplay/NodeBB/issues/335))
* Support for **four** new languages, Italian (it) and Czech (cs), Simplified Chinese (zh_CN), and Arabic (ar)
* [Topic forking](https://github.com/designcreateplay/NodeBB/issues/524)
* [Category outgoing links](https://github.com/designcreateplay/NodeBB/issues/665)
* [Moving posts between topics](https://github.com/designcreateplay/NodeBB/issues/667)
* [Support for usernames with unicode characters](https://github.com/designcreateplay/NodeBB/issues/724)
* [Ability to select board language via Admin Panel](https://github.com/designcreateplay/NodeBB/issues/728)
* [Ability to override the default `robots.txt`](https://github.com/designcreateplay/NodeBB/issues/732)
* [Ability to change usernames](https://github.com/designcreateplay/NodeBB/issues/745)
* [Fixed issue where client side was getting old client-side js](https://github.com/designcreateplay/NodeBB/issues/784)
* [Fixes to French translation](https://github.com/designcreateplay/NodeBB/pull/790)
* New composer styling (at bottom of screen)
* Instant Messaging / Chat front-end rewritten
* Web Socket backend rewritten

### v0.2.1

* Desktop Notifications (via [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/notification) -- thanks @psychobunny)
* Chat Modal fixes (issues [#690](https://github.com/designcreateplay/NodeBB/issues/690), [#691](https://github.com/designcreateplay/NodeBB/issues/691), [#697](https://github.com/designcreateplay/NodeBB/issues/645))
* Topic RSS feeds now working again ([issue #703](https://github.com/designcreateplay/NodeBB/issues/703))
* Restriction on topic and category title lengths ([issue #705](https://github.com/designcreateplay/NodeBB/issues/705))
* Unicode Slugs ([issue #708](https://github.com/designcreateplay/NodeBB/issues/708))
* Social sharing buttons can now be hidden via admin panel option ([issue #712](https://github.com/designcreateplay/NodeBB/issues/712))
* [[Upgrade steps|Upgrading NodeBB]] have been simplified

### v0.2.0

* Unread notifications are now automatically marked read when a topic is accessed ([issue #219](https://github.com/designcreateplay/NodeBB/issues/219))
* Third-party plugins can now introduce scripts into NodeBB ([issue #400](https://github.com/designcreateplay/NodeBB/issues/400))
* Privilege Thresholds can now be disabled, if desired ([issue #528](https://github.com/designcreateplay/NodeBB/issues/528))
* Better responsive handling (issues [#539](https://github.com/designcreateplay/NodeBB/issues/539), [#552](https://github.com/designcreateplay/NodeBB/issues/552))
* New permissions system ([issue #565](https://github.com/designcreateplay/NodeBB/issues/565))
* System-only user groups ([issue #566](https://github.com/designcreateplay/NodeBB/issues/566))
* Ability to upload multiple images in multiple composers ([issue #575](https://github.com/designcreateplay/NodeBB/issues/575))
* Search Re-indexing is no longer open to public ([issue #579](https://github.com/designcreateplay/NodeBB/issues/579))
* Cache buster ([issue #586](https://github.com/designcreateplay/NodeBB/issues/586))
* Notification count now shown in favicon ([issue #610](https://github.com/designcreateplay/NodeBB/issues/610))
* Dropdown added to show recently chatted-with users ([issue #615](https://github.com/designcreateplay/NodeBB/issues/615))
* Socket reconnection rejoins rooms that were inadvertently left on disconnection ([issue #652](https://github.com/designcreateplay/NodeBB/issues/652))
* Language files for Spanish, French, and German
* Bug Fixes ([#396](https://github.com/designcreateplay/NodeBB/issues/396), [#435](https://github.com/designcreateplay/NodeBB/issues/435), [#519](https://github.com/designcreateplay/NodeBB/issues/519), [#553](https://github.com/designcreateplay/NodeBB/issues/553), [#557](https://github.com/designcreateplay/NodeBB/issues/557), [#560](https://github.com/designcreateplay/NodeBB/issues/560), [#616](https://github.com/designcreateplay/NodeBB/issues/616), [#619](https://github.com/designcreateplay/NodeBB/issues/619))

### v0.1.1

v0.1.1 is contains several security fixes -- users are encouraged to upgrade to this version as soon as possible.

* Logging out should return you to where you were previously ([issue #358](https://github.com/designcreateplay/NodeBB/issues/493))
* Fixed an issue with image uploading ([issue #497](https://github.com/designcreateplay/NodeBB/issues/497))
* New installs should no longer ask you to update the schema ([issue #502](https://github.com/designcreateplay/NodeBB/issues/502))
* Password reset is no longer available to people who have not set up email ([issue #507](https://github.com/designcreateplay/NodeBB/issues/507))
* Clicking on incoming chats now works in the `/notifications` page ([issue #514](https://github.com/designcreateplay/NodeBB/issues/514))
* Minor bug re: themes not switching properly ([issue #517](https://github.com/designcreateplay/NodeBB/issues/517))
* Interstitial `/outgoing` page now refers to the site title, not "NodeBB" ([issue #518](https://github.com/designcreateplay/NodeBB/issues/518))
* [Google Analytics!](https://github.com/julianlam/nodebb-plugin-google-analytics) ([issue #522](https://github.com/designcreateplay/NodeBB/issues/522))
* Minor improvement to the composer ([issue #525](https://github.com/designcreateplay/NodeBB/issues/525))
* Security issue re: `/plugins/fireHook` ([issue #533](https://github.com/designcreateplay/NodeBB/issues/533))
* Made the Register/Login link more obvious ([issue #535](https://github.com/designcreateplay/NodeBB/issues/535))
* Recent topics now have a corresponding RSS feed ([issue #536](https://github.com/designcreateplay/NodeBB/issues/536))
* Categories can now be selected via hexadecimal colour codes ([issue #540](https://github.com/designcreateplay/NodeBB/issues/540))

### v0.1.0
* Better notifications handling ([issue #219](https://github.com/designcreateplay/NodeBB/issues/219))
* Category ordering ([issue #288](https://github.com/designcreateplay/NodeBB/issues/288))
* Stylistic revamp of the category view (topic listing) ([issue #333](https://github.com/designcreateplay/NodeBB/issues/333))
* Dedicated notifications page (`/notifications`) ([issue #336](https://github.com/designcreateplay/NodeBB/issues/336))
* Handling of expired notifications ([issue #337](https://github.com/designcreateplay/NodeBB/issues/337))
* Updates to the admin panel ([issue #338](https://github.com/designcreateplay/NodeBB/issues/338))
* New hooks: `filter:avatar.get`, `action:avatar.save` ([issue #340](https://github.com/designcreateplay/NodeBB/issues/340))
* Ability to disable the `/outgoing` page on link click ([issue #345](https://github.com/designcreateplay/NodeBB/issues/345))
* Changes to settings in the admin panel no longer require a restart ([issue #353](https://github.com/designcreateplay/NodeBB/issues/353))
* Socket disconnections are less obtrusive ([issue #354](https://github.com/designcreateplay/NodeBB/issues/354))
* Better handling of images on mobile responsive view ([issue #374](https://github.com/designcreateplay/NodeBB/issues/374))
* NodeBB now responds properly to all hostnames ([issue #375](https://github.com/designcreateplay/NodeBB/issues/375))
* Plugins can now route CSS files to be loaded ([issue #383](https://github.com/designcreateplay/NodeBB/issues/383))
* `/recent/` now lists topics from the last 7 days ([issue #394](https://github.com/designcreateplay/NodeBB/issues/394))
* Fixes to the chat modal (issues [#397](https://github.com/designcreateplay/NodeBB/issues/397), [#434](https://github.com/designcreateplay/NodeBB/issues/434))
* Better SEO handling (theoretically...) ([issue #401](https://github.com/designcreateplay/NodeBB/issues/401))
* More plugin hooks ([issues [#402](https://github.com/designcreateplay/NodeBB/issues/402), [#407](https://github.com/designcreateplay/NodeBB/issues/407))
* Better IE9 compatibility ([issue #417](https://github.com/designcreateplay/NodeBB/issues/417))
* Theme engine now takes themes from NPM only ([issue #418](https://github.com/designcreateplay/NodeBB/issues/418))
* Header brand can now be an image, text, or both ([issue #425](https://github.com/designcreateplay/NodeBB/issues/425))
* Tweaks to the top bar (user profile) ([issue #426](https://github.com/designcreateplay/NodeBB/issues/426))
* Themes can now use static assets (images, backgrounds, etc) ([issue #427](https://github.com/designcreateplay/NodeBB/issues/427))
* The footer now only appears on the `/` route ([issue #429](https://github.com/designcreateplay/NodeBB/issues/429))
* Updates to the way pinned topics are handled internally (issues [#433](https://github.com/designcreateplay/NodeBB/issues/433), [#457](https://github.com/designcreateplay/NodeBB/issues/457))
* Fixes to the privilege thresholds ([issue #445](https://github.com/designcreateplay/NodeBB/issues/445))
* Username login in no longer case sensitive [issue #448](https://github.com/designcreateplay/NodeBB/issues/448))
* Notification dropdown now properly handles long titles ([issue #452](https://github.com/designcreateplay/NodeBB/issues/452))
* Locally installed plugins are no longer supported ([issue #455](https://github.com/designcreateplay/NodeBB/issues/455))
* Added an "Admin" button to the top bar, for admins ([issue #459](https://github.com/designcreateplay/NodeBB/issues/459))
* Banning a user now takes effect immediately ([issue #462](https://github.com/designcreateplay/NodeBB/issues/462))
* Plugins can now be turned on and off without a server restart ([issue #478](https://github.com/designcreateplay/NodeBB/issues/478))

### v0.0.7 ([Milestone issues](https://github.com/designcreateplay/NodeBB/issues?milestone=7&state=closed))
* Bootstrap 3 integration (issues [#168](https://github.com/designcreateplay/NodeBB/issues/168), [#169](https://github.com/designcreateplay/NodeBB/issues/169))
* Release of a default theme to be shipped with NodeBB
* Dynamically updating page URL to show post ([issue #185](https://github.com/designcreateplay/NodeBB/issues/185))
* Numerous updates to the chat module (issues [#169](https://github.com/designcreateplay/NodeBB/issues/169), [#208](https://github.com/designcreateplay/NodeBB/issues/208), [#209](https://github.com/designcreateplay/NodeBB/issues/209), [#210](https://github.com/designcreateplay/NodeBB/issues/210), [#211](https://github.com/designcreateplay/NodeBB/issues/211), [#213](https://github.com/designcreateplay/NodeBB/issues/213))
* Dedicated NodeBB Theme ([issue #195](https://github.com/designcreateplay/NodeBB/issues/195))
* Topic-based notifications are automatically marked read if you go to the topic directly ([issue #219](https://github.com/designcreateplay/NodeBB/issues/219))
* Category creation ([issue #228](https://github.com/designcreateplay/NodeBB/issues/228))
* Better search results + user searching (issues [#205](https://github.com/designcreateplay/NodeBB/issues/205), [#229](https://github.com/designcreateplay/NodeBB/issues/229))
* User Groups ([issue #230](https://github.com/designcreateplay/NodeBB/issues/230))
* `nodebb-plugin-markdown` now sanitizes HTML input by default (issues [#214](https://github.com/designcreateplay/NodeBB/issues/214), [#251](https://github.com/designcreateplay/NodeBB/issues/251))
* Fixed javascript-less view of NodeBB ([issue #253](https://github.com/designcreateplay/NodeBB/issues/253))
* Dropped use of [node-rss](https://npmjs.org/package/node-rss) in favour of [rss](https://npmjs.org/package/rss) ([issue #258](https://github.com/designcreateplay/NodeBB/issues/258))
* Links to RSS feeds are now shown in the breadcrumbs ([issue #259](https://github.com/designcreateplay/NodeBB/issues/259))
* Maximum password length restriction removed ([issue #261](https://github.com/designcreateplay/NodeBB/issues/261))
* Better installation script (issues [#264](https://github.com/designcreateplay/NodeBB/issues/264), [#265](https://github.com/designcreateplay/NodeBB/issues/265), [#266](https://github.com/designcreateplay/NodeBB/issues/266), [#275](https://github.com/designcreateplay/NodeBB/issues/275))
* Added Heroku support (dynamic port via the `PORT` environment variable)
* Minor refactoring of saved data (issues [#286](https://github.com/designcreateplay/NodeBB/issues/286), [#287](https://github.com/designcreateplay/NodeBB/issues/287), [#303](https://github.com/designcreateplay/NodeBB/issues/304))
* Drag/drop uploaded images are now placed inline instead of attachment-style ([issue #294](https://github.com/designcreateplay/NodeBB/issues/294))
* Automatic updating of timestamps ([issue #306](https://github.com/designcreateplay/NodeBB/issues/306))
* CSRF fix for `/logout` route ([issue #315](https://github.com/designcreateplay/NodeBB/issues/315))
* Reduce unnecessary calls to Redis (re: category view) (issues [#320](https://github.com/designcreateplay/NodeBB/issues/320), [#321](https://github.com/designcreateplay/NodeBB/issues/321))
* Online users' page (`/users/online`) ([issue #323](https://github.com/designcreateplay/NodeBB/issues/323))
* Fixed script injection bug in post content ([issue #329](https://github.com/designcreateplay/NodeBB/issues/329))
* Login and `/outgoing` cancelation now take you back to the previous page ([issue #341](https://github.com/designcreateplay/NodeBB/issues/341))
* Asynchronous loading of middlewares ([issue #349](https://github.com/designcreateplay/NodeBB/issues/349))
* Some changes to the admin panel no longer require a restart ([issue #353](https://github.com/designcreateplay/NodeBB/issues/353))
* Revamped reconnection notification ([issue #354](https://github.com/designcreateplay/NodeBB/issues/354))
* NodeBB now accessible via multiple addresses irrespective of `base_url` ([issue #356](https://github.com/designcreateplay/NodeBB/issues/356))
* Ability to bind NodeBB to a specific IP address ([issue #359](https://github.com/designcreateplay/NodeBB/pull/359))
* Topics now have a meta description tag ([issue #362](https://github.com/designcreateplay/NodeBB/issues/362))

### v0.0.6
* More user management options (bans, ip bans) ([issue #125](https://github.com/designcreateplay/NodeBB/issues/125))
* Introduction of dedicated `error.log`, with better logging capability
* Fulltext search through Reds
* Chat logs are now saved ([issue #109](https://github.com/designcreateplay/NodeBB/issues/109))
* Better page titles and notifications
* Username mentions ([issue #164](https://github.com/designcreateplay/NodeBB/issues/164)) - through use of [nodebb-plugin-mentions](https://github.com/julianlam/nodebb-plugin-mentions) package, included with all future installs
* Drag/Drop uploader fixes (Issues [#172](https://github.com/designcreateplay/NodeBB/issues/172), [#173](https://github.com/designcreateplay/NodeBB/issues/173), [#174](https://github.com/designcreateplay/NodeBB/issues/174), [#175](https://github.com/designcreateplay/NodeBB/issues/175), [#182](https://github.com/designcreateplay/NodeBB/issues/182))
* Favourited posts are now accessible via the user profile
* You can no longer access a deleted topic via its URL ([issue #198](https://github.com/designcreateplay/NodeBB/issues/198))
* Lots of bug fixes, stability upgrades, and refactoring to reduce technical debt

### v0.0.5
* Basic plugin system (with hooks and sample plugins) ([issue #143](https://github.com/designcreateplay/NodeBB/issues/143))
* Infinite scrolling on topics, categories and user pages ([issue #141](https://github.com/designcreateplay/NodeBB/issues/141))
* Better page titles ([issue #160](https://github.com/designcreateplay/NodeBB/issues/160))
* Improved notification handling ([issue #137](https://github.com/designcreateplay/NodeBB/issues/134))
* Category removal/disable ([issue #93](https://github.com/designcreateplay/NodeBB/issues/93))
* External link interpage ([issue #154](https://github.com/designcreateplay/NodeBB/issues/154))

### v0.0.4
* Theming manager to allow third-party bootstrap themes to be uploaded/installed ([issue #92](https://github.com/designcreateplay/NodeBB/issues/92))
* Ability to add/delete categories in the admin panel ([issue #93](https://github.com/designcreateplay/NodeBB/issues/93))
* `sitemap.xml` for better search engine indexing ([issue #96](https://github.com/designcreateplay/NodeBB/issues/96))
* Fixed Twitter Registrations ([issue #131](https://github.com/designcreateplay/NodeBB/issues/131))
* Open Graph tags present on most pages ([issue #116](https://github.com/designcreateplay/NodeBB/issues/116))
* Improved post composer styling ([issue #137](https://github.com/designcreateplay/NodeBB/issues/137), etc)
* Various UI fixes ([issue #95](https://github.com/designcreateplay/NodeBB/issues/95), etc)
* Bugfixes and stability updates

### v0.0.3 ([Milestone Issues](https://github.com/designcreateplay/NodeBB/issues?milestone=2&page=1&state=closed))
* Bugfixes and stability updates
* NodeBB can now be installed into a subfolder (e.g. example.org/forum)
* User and Category editing tools for the administration panel