Why FW/1? Read the [introductory blog post](http://corfield.org/blog/post.cfm/introducing-framework-one) to learn more about the framework.

* [[Developing Applications Manual]]
* [[Reference Manual]]
* [[Using Subsystems]]
* [[FW/1 Site Showcase]]
* [[Roadmap]]
* [Sean Corfield's Blog](http://corfield.org/blog/archives.cfm/category/fw1)
* [FW/1 Google Group](http://groups.google.com/group/framework-one/topics) (mailing list)
* [Twitter](http://twitter.com/search/%23FW1)

### Presentations

#### FW/1 v2.2

 * [Building REST APIs With FW/1 2.2](http://junkheap.net/blog/2013/11/15/building-rest-apis-with-fw-slash-1-2-dot-2/) by Marcin Szczepanski

#### FW/1 v2.0
* [Crash Course in MVC With FW/1](http://www.neiland.net/blog/article/crash-course-in-mvc-with-fw1/) by Steven Neiland
* [Adding Structure to ColdFusion Applications with FW/1](http://www.ccfug.org/presentations/adding-structure-to-coldfusion-applications-with-fw1/) Introductory FW/1 presentation covering MVC basics, FW/1 views, layouts, controllers, services and dependency injection at a high level by [Marcin Szczepanski](https://github.com/marcins) 
* [Adding Structure to ColdFusion Applications with FW/1: Beyond the Basics](https://github.com/marcins/cfobjective2012) CF.Objective(ANZ) 2012 presentation by Marcin Szczepanski - some overlap with presentation above, but then covers DI, Routes, Sub-Systems and Testing in some more detail. No recording, just slides and code.
* [Simple MVC with FW/1](http://experts.adobeconnect.com/p25327261/) by Daria Norris  [code](http://www.cfgothchic.com/blog/post.cfm/more-fw-1-resources)

#### FW/1 v1.0
* [FW/1 - The Invisible Framework](http://www.carehart.org/cfmeetuprecordings/20100204_CFMeetup_%20FW_1%20-%20The%20Invisible%20Framework,%20Sean%20Corfield_0.mp4) by Sean Corfield (references FW/1 v1.0)
* [Hotel Delta's Introduction to Framework One](https://github.com/HotelDelta/FW1-Miscellany/raw/master/FrameworkOneIntro.pdf) (PDF - references FW/1 v1.x)

### Some Interesting discussions on Google Groups

Please note that some of the older discussions may refer to doController which was not officially supported and later changed to Controller. There may be additional changes made in newer versions so always refer to the [[Reference Manual]] when in doubt - these posts are just to help you get an idea on what direction to go.

* [Where to put DSN?](http://groups.google.com/group/framework-one/browse_thread/thread/8a76a13a51630ef5)
* [Bypass framework for certain pages/scheduled tasks](http://groups.google.com/group/framework-one/browse_thread/thread/140c6638ebb6671d)
* [Getting data/Displaying menus for a specific section/layout](http://groups.google.com/group/framework-one/browse_thread/thread/307142b6d99aafd6)
* [Another discussion on displaying menus in layout](http://groups.google.com/group/framework-one/browse_thread/thread/366b9d061e89a637)
* [AJAX calls and bypassing security check for .cfc extensions](http://groups.google.com/group/framework-one/browse_thread/thread/41b391a2eda65989/90c4cfc4598632f9#90c4cfc4598632f9)
* [Tips on making implicit service calls](http://groups.google.com/group/framework-one/browse_thread/thread/6d15f8343a3fbe85)
* [More tips on implicit service calls](http://groups.google.com/group/framework-one/browse_thread/thread/08adfb6bd48e38d0)
* [Save,validate,redirect use-case](http://groups.google.com/group/framework-one/browse_thread/thread/4d3d392b7174a350)
* [Explicitly calling services](http://groups.google.com/group/framework-one/browse_thread/thread/989eec0435953a1d)
* [Coldspring and FW/1](http://groups.google.com/group/framework-one/browse_thread/thread/a8a9e7714c38fabd)
* [Good advice from Sean](http://groups.google.com/group/framework-one/browse_thread/thread/985c9cb95fcf8076)
* [Fusebox to FW/1 transition](http://groups.google.com/group/framework-one/browse_thread/thread/953952de820d1174)
* [Why do we have implicit service calls](http://groups.google.com/group/framework-one/browse_thread/thread/0e5e2fd2bd3bb643)
* [What is the different between "service" and "model"?](http://groups.google.com/group/framework-one/browse_thread/thread/99cc833de89f2b26)
* [Supress implicit calls + notes about upcoming v2.0](http://groups.google.com/group/framework-one/browse_thread/thread/7374ed805adda994)
* [Best practices for calling controllers vs controllers&services](http://groups.google.com/group/framework-one/browse_thread/thread/5918e121648a3359)
* [More best practices](http://groups.google.com/group/framework-one/browse_thread/thread/659af5acb8ce3603)
* [Development settings to prevent caching controllers/services](http://groups.google.com/group/framework-one/browse_thread/thread/b533ba9ce26c2efb/6e516fc2007fdea3)
* [Contributing to Github](http://groups.google.com/group/framework-one/browse_thread/thread/ac16964643642e3a/53a1901b1a32cede)

### Full list of methods called automatically when FW/1 is asked for section.item

1. controllers/section.cfc:before()
2. controllers/section.cfc:startitem()
3. controllers/section.cfc:item()
4. services/section.cfc:item()
5. (any service calls that were added via the service() API call)
6. controllers/section.cfc:enditem()
7. controllers/section.cfc:after() 

### URL Rewrites

* http://groups.google.com/group/framework-one/browse_thread/thread/82a5494411f69d33/f790de14111fe8df#f790de14111fe8df
* http://groups.google.com/group/framework-one/browse_thread/thread/ed26ce70c17cf92f/c1c751bd401b6bd2#c1c751bd401b6bd2
* http://groups.google.com/group/framework-one/browse_thread/thread/82a5494411f69d33/2af895907a887645#2af895907a887645
* http://groups.google.com/group/framework-one/browse_thread/thread/7afa88cd83038f31/abda14f0b8c45713#abda14f0b8c45713
* http://groups.google.com/group/framework-one/browse_thread/thread/2f65388df9ab202e/221a3f5793023fb9

#### Apache/ISAPI Rewrite Rules for SES URLs without the index.cfm

```cfg
Options +FollowSymlinks
RewriteEngine On

# exclude files from rewriting
RewriteCond %{REQUEST_FILENAME} !-f
# exclude directories from rewriting
RewriteCond %{REQUEST_FILENAME} !-d
# exclude static files
RewriteCond %{REQUEST_URI} !^.*\.(bmp|css|gif|htc|html?|ico|jpe?g|js|pdf|png|swf|txt|xml)$

# rewrite rules, NS skips rewrite rule for internal sub-requests
# for FW/1, removes index.cfm from the URL
RewriteRule ^(.*)$ /index.cfm/$1 [NS,L]

# sends 404 to the same action as onMissingView
ErrorDocument 404 /index.cfm?action=public:error.notfound 
```
** Resin (Railo Express) conf for SES URLs without the index.cfm**
*rein.conf*
```cfg
<host>
...
 <rewrite-dispatch>
<!-- http://caucho.com/resin-3.1/doc/rewrite-tags.xtp -->
<dispatch regexp="\.(jsp|cfm|cfc|php|gif|css|jpg|png)" />
<dispatch regexp="^/railo-context/" />
<forward regexp="^/(.*)" target="/index.cfm/$1" />
 </rewrite-dispatch> 
```

### Object Factories

Here are some great ColdSpring resources to get you thinking about bean factories, when you're ready, compliments of Brian Rinaldi, Brian Kotek and Kevan Stannard:

Also see: [DI/1](https://github.com/seancorfield/di1) is a very lightweight, convention over configuration, dependency injection (inversion of control) framework for ColdFusion 

* http://www.remotesynthesis.com/post.cfm/a-beginner-s-guide-to-the-coldspring-framework-for-coldfusion
* http://coldspringframework.org/coldspring/examples/quickstart/
* http://www.theserverside.com/news/1363647/Using-The-ColdSpring-Dependency-Injection-Framework-for-ColdFusion
* http://objectorientedcoldfusion.org/dependency-injection.html