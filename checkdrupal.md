


 
 
 
  
5)How to create custom registration form in drupal-    
            open any custom or contributed module & write the code given below to create custom form.
6)Comments:-
             1)this $form['#prefix'] is used to show the html before the form.

             2)this $form['fname'] is the text field we will define the properties of the field in an array & we will take the above fields to create the form fields with submit button.
    Now create a link that will call this form on a page like create user page.
     write given below hook _menu or test _ menu.
      
In this link in page call back we will pass drupal_get_form & in page arguments pass create _user_form function & in access argument as true means accessible by all.like anonymous user,admin & authenticated user.
      Now save it & clear the cache & check the url in the browser as given below.
      Now to call the submit functionality of form write the code as given below.
 
 
1) now to put the content which is added from back end to pages in the front end.now open page.tpl.php file & remove some html & paste the code as given below.
2) comments:-   
              now check in browser & in front page click on link 1 or link 2, then you will see particular page description with which that particular link is related.
  
3) now we will add the menu in page.tpl.php page which was added previously in home page in (page -front.tpl.php) file.so that menu can appear on all pages.
       page--front.tpl.php is used only for home page & page.tpl.php
       is used for all pages.
   now open page.tpl.php & write the code given below in particular content area. we will discuss about it later this code to show the user login in front end.now check it in browser  after clicking on any link.
4)comments:- 
             a) In this           is inbuilt variable of drupal to print title of the page.
             b)title -prefix & suffix also drupal inbuilt variables & these variables are managed from admin panel.
             c) $ messages is used to print messages like any error message or success message.
             d) in$ page ["help"] help in region you can check it in prospect.info file we can add multiple blocks or modules or views to a particular region & this will be discussed later.
5)this is the syntax to print the blocks or modules which are set in help region by admin panel.
        
      Now through login panel you can enter into admin  panel.
 
 62. What is cron in drupal ?
A command scheduler that executes commands or scripts (e.g. scripts to backup a database) automatically at specified time and date intervals. Drupal uses a “cron job” to perform periodic tasks that help Drupal to run smoothly and efficiently.
60. What is clean URL in Drupal ?
A URL that does not contain code. By default, Drupal uses and generates URLs for your site’s pages that look like “http://www.example.com/?q=node/83.” By enabling clean URLs this will be rewritten to “http://www.example.com/node/83”.
59. What is Drupal child ?
Objects that can have hierarchical relationships, such as menu items, book pages, taxonomy terms and so on. A “child” menu item, for example, is nested under another menu item, which is referred to as the “parent” menu item.
58. What is drupal cache ?
The core Drupal cache stores assembled pages and blocks for anonymous visitors in the cache tables in the database. Other popular Drupal caching options include boost,memcache, and authcache.
57. What are breadcrumbs ?
The set of links, usually near the top of the page, that shows the path you followed to locate the current page. For example, it might show Home > Drupal > Current Events > News Articles, meaning that you started at the home page, clicked on “Drupal” in the menu, then selected “Current Events” in the sub-menu, and finally selected, “News Articles.” The term breadcrumbs is borrowed from Hansel and Gretel, who left crumbs of bread along their path so they could find their way back out of the forest.
56. What is an argument in drupal ?
A section of the path for a page on a Drupal website. In the path /node/937 the first argument is “node”, and the second is “937”. Some modules, most notably Views, allow the use of “wildcard” arguments that allow a particular page to vary depending on context.
55. What is a Base Theme in Drupal ?
A Base theme is a well-written set of CSS and template files that a theme developer can make use of in a new custom theme. Theme developers can make sub themes to override the default base theme. 
54. What is drupal panels ?
The drupal panels is a module in drupal which allows a drupal website administrator to create customized layouts for multiple uses. At its core it is a drag and drop content manager that lets you visually design a layout and place content within that layout. Integration with other systems allows you to create nodes that use this, landing pages that use this, and even override system pages such as taxonomy and the node page so that you can customize the layout of your site with very fine grained permissions.
53. What is drupal 8 ?
The Most Customizable, Adaptable Drupal Release Ever, Drupal 8 will set a new standard for ease of use, while offering countless new ways to tailor and deploy your content to the Web. Easily customize data structures, listings, and pages, and take advantage of new capabilities for displaying data on mobile devices, building APIs, and adapting to multilingual needs.
Important Points -
·         Mobile in its DNA
·         Multilingual Capabilities
·         New Configuration Management
·         Built-in Web Services
·         Effortless Authoring  
·         Fun and Fast Theming
·         Views, Out of the Box
·         Field Power
·         Better Markup with HTML 5
·         Industry Standard Approach
 
 Read more here https://drupal.org/drupal-8.0
at 11:34 AM No comments: Links to this post
Email ThisBlogThis!Share to TwitterShare to FacebookShare to Pinterest
Labels: drupal 8, features
52. How do you convert PSD to drupal theme ?
PSD files are the raw photoshop files used to generate the graphics in a theme. You need to convert the PSD to regular html/css theme, then you have to follow the steps for creating a drupal theme.Know more about file system in drupal theme here http://drupal-interview-questions.blogspot.in/2011/12/50-which-are-files-in-typical-drupal.html
at 11:32 AM No comments: Links to this post
Email ThisBlogThis!Share to TwitterShare to FacebookShare to Pinterest
Labels: drupal theme, psd, psd file
Tuesday, April 8, 2014
Drupal Interview Questions and Answers ( a set of 51 questions)
    51. Explain Drupal User, Permission, Role in Drupa...
    50. Which are the files in a typical drupal theme ...
    49. Compare Joomla and Drupal Terminology
    48. Name a few Good drupal sites.
    47. What are the technical differences between Joo...
    47. How to migrate your joomla site to Drupal site...
    46. How to Install Themes in your drupal website
    45. How to Create Content in Drupal ?
    44. How URL Aliases works in Drupal ?
    42. What is Content Construction Kit (CCK) in Drup...
    41 The Drupal flow
    43. Drupal Features / Drupal Benefits / Why Use Dr...
    40. The search features in Drupal are excellent, a...
    39. Drupal is flexible at handling events automati...
    38. what a module is in Drupal and what the proces...
    37. Which are the core optional modules in drupal ...
    36. Is it possible to disable the core required mo...
    35. Which are the core required modules in drupal ...
    34. How to enable clean urls in drupal ?
    33. What is PDO?
    32. What are the browser requirements for Drupal ?...
    31. What are systems requirements for drupal insta...
    30. Explain the capabilities of views module.
    29. How to port a joomla template to drupal ?
    28. List the features of Drupal
    27. What is difference between Diff and Patch
    26. What is a patch?
    25. How to post videos from mobile to Drupal websi...
    24. List the SEO modules available in Drupal.
    23. List the modules required for building a socia...
    22. Explain the function and working of Dashboard ...
    21. How To Define New Regions in Drupal
    20. Explain Region, Block, Menu in drupal ..
    19. Explain the path system of drupal ?
    18 . How database system of drupal works ?
    17 explain Taxonomy in drupal .
    16. Concept of Comment in Drupal .
    15. Explain the concept of node in drupal.
    14. Explain User, Permission, Role in drupal.
    13. What is a Module in drupal ?
    12. How to interact with Drupal search system ?
    11. Explain the menu system in Drupal ? Purpose of...
    10 what is Database abstraction layer in Drupal ?
    9. What are hooks in Drupal ?
    8. Can I use Drupal on the command line?
    7. Why are so many Drupal versions available - 4.x...
    6. What are GNU Licenses ?
    5. What is an Open source software ?
    4. What is Drupal ?
    3. Which are commonly used PHP based CMSs ?
    2. What is a web content Management system ?
    1. What is a CMS ?
at 10:17 AM No comments: Links to this post
Email ThisBlogThis!Share to TwitterShare to FacebookShare to Pinterest
Sunday, January 8, 2012
Top Drupal Modules for Search Engine Optimization (SEO)
The Below list is a comprehensive list of Drupal Modules for SEO. The list of drupal modules includes all the important Drupal SEO Modules. The drupal modules description can be viewed by clicking the title and modules can be downloaded directly from here by clicking on download link below each module overview. The Drupal SEO Modules list is not arranged in any order. Please feel free to suggest any other drupal modules which are important for Search Engine Optimization of drupal websites.
1. Pathauto
The Pathauto module automatically generates URL/path aliases for various kinds of content (nodes, taxonomy terms, users) without requiring the user to manually specify the path alias. This allows you to have URL aliases like /category/my-node-title instead of /node/123. The aliases are based upon a "pattern" system that uses tokens which the administrator can change.
Click here to Download Pathauto 7.x
2. Google Analytics
Adds the Google Analytics web statistics tracking system to your website.
The module allows you to add the following statistics features to your site:
    Single/multi/cross domain tracking
    Selectively track/exclude certain users, roles and pages
    Monitor what type of links are tracked (downloads, outgoing and mailto)
    Monitor what files are downloaded from your pages
    Custom variables support with tokens
    Custom code snippets
    Site Search support
    AdSense support
    Tracking of Goals
    Anonymize visitors IP address
    Cache the Google Analytics code on your local server for improved page loading times
    Access denied (403) and Page not found (404) tracking
    DoNotTrack support (non-cached content only)

Click here to Download Google Analytics 7.x
3. Nodewords
This project allows you to add meta tags to Drupal pages, both manually and automatically based on various settings. Paying attention to meta tags, such as keywords, description and canonical URL, may help obtain better search engine positioning.
Click here to Download Nodewords 6.x

4. Global redirect
GlobalRedirect is a simple module which…
    Checks the current URL for an alias and does a 301 redirect to it if it is not being used.
    Checks the current URL for a trailing slash, removes it if present and repeats check 1 with the new request.
    Checks if the current URL is the same as the site_frontpage and redirects to the frontpage if there is a match.
    Checks if the Clean URLs feature is enabled and then checks the current URL is being accessed using the clean method rather than the 'unclean' method.
    Checks access to the URL. If the user does not have access to the path, then no redirects are done. This helps avoid exposing private aliased node's.
    Make sure the case of the URL being accessed is the same as the one set by the author/administrator. For example, if you set the alias "articles/cake-making" to node/123, then the user can access the alias with any combination of case.
    Most of the above options are configurable in the settings page. In Drupal 5 you can access this after enabling the globalredirect_admin module. In Drupal 6, the settings page is bundled into the module

Click here to Download Global redirect 7.x
5. Page title
The word "title" is a bit overloaded. Every piece of content in Drupal has a title, and so does every page. The page title is the one found in the HTML head inside the
at 12:31 PM 1 comment: Links to this post
Email ThisBlogThis!Share to TwitterShare to FacebookShare to Pinterest
Saturday, January 7, 2012
Drupal SEO Modules
Top Drupal Modules for Search Engine Optimization (SEO)
The Below list is a comprehensive list of Drupal Modules for SEO. The list of drupal modules includes all the important Drupal SEO Modules. The drupal modules description can be viewed by clicking the title and modules can be downloaded directly from here by clicking on download link below each module overview. The Drupal SEO Modules list is not arranged in any order. Please feel free to suggest any other drupal modules which are important for Search Engine Optimization of drupal websites.
1. Pathauto
The Pathauto module automatically generates URL/path aliases for various kinds of content (nodes, taxonomy terms, users) without requiring the user to manually specify the path alias. This allows you to have URL aliases like /category/my-node-title instead of /node/123. The aliases are based upon a "pattern" system that uses tokens which the administrator can change.
Click here to Download Pathauto 7.x
2. Google Analytics

Adds the Google Analytics web statistics tracking system to your website.
The module allows you to add the following statistics features to your site:
    Single/multi/cross domain tracking
    Selectively track/exclude certain users, roles and pages
    Monitor what type of links are tracked (downloads, outgoing and mailto)
    Monitor what files are downloaded from your pages
    Custom variables support with tokens
    Custom code snippets
    Site Search support
    AdSense support
    Tracking of Goals
    Anonymize visitors IP address
    Cache the Google Analytics code on your local server for improved page loading times
    Access denied (403) and Page not found (404) tracking
    DoNotTrack support (non-cached content only)

Click here to Download Google Analytics 7.x
3. Nodewords
This project allows you to add meta tags to Drupal pages, both manually and automatically based on various settings. Paying attention to meta tags, such as keywords, description and canonical URL, may help obtain better search engine positioning.
Click here to Download Nodewords 6.x

4. Global redirect

GlobalRedirect is a simple module which…
    Checks the current URL for an alias and does a 301 redirect to it if it is not being used.
    Checks the current URL for a trailing slash, removes it if present and repeats check 1 with the new request.
    Checks if the current URL is the same as the site_frontpage and redirects to the frontpage if there is a match.
    Checks if the Clean URLs feature is enabled and then checks the current URL is being accessed using the clean method rather than the 'unclean' method.
    Checks access to the URL. If the user does not have access to the path, then no redirects are done. This helps avoid exposing private aliased node's.
    Make sure the case of the URL being accessed is the same as the one set by the author/administrator. For example, if you set the alias "articles/cake-making" to node/123, then the user can access the alias with any combination of case.
    Most of the above options are configurable in the settings page. In Drupal 5 you can access this after enabling the globalredirect_admin module. In Drupal 6, the settings page is bundled into the module

Click here to Download Global redirect 7.x
5. Page title
The word "title" is a bit overloaded. Every piece of content in Drupal has a title, and so does every page. The page title is the one found in the HTML head inside the
6. SEO Checklist
7.Drupal SEO Tools
at 12:20 PM No comments: Links to this post
Email ThisBlogThis!Share to TwitterShare to FacebookShare to Pinterest
Labels: drupal, Drupal Modules, drupal SEO modules
Older Posts Home
Subscribe to: Posts (Atom)
Blog Archive
    ?  2014 (17)
        ?  April (17)
            67. What is render array in drupal ?
            66. What is drupal region ?
            65. What is permission in drupal ?
            64. What is Git in drupal ?
            63. What is DrupalCon and Druplicon ?
            62. What is cron in drupal ?
            61. What is critical path ?
            60. What is clean URL in Drupal ?
            59. What is Drupal child ?
            58. What is drupal cache ?
            57. What are breadcrumbs ?
            56. What is an argument in drupal ?
            55. What is a Base Theme in Drupal ?
            54. What is drupal panels ?
            53. What is drupal 8 ?
            52. How do you convert PSD to drupal theme ?
            Drupal Interview Questions and Answers ( a set of ...
    ?  2012 (2)
    ?  2011 (13)
    ?  2010 (40)
Total Pageviews
122790
Followers
Labels
    abstraction layer (1)
    answers (4)
    argument drupal (1)
    base theme (1)
    block (1)
    breadcrumbs (1)
    browser compatibility (1)
    cache (1)
    CCK (1)
    CCK Module in Drupal (1)
    child in drupal (1)
    clean urls (1)
    clean urls in drupal (2)
    cms (1)
    command line (1)
    comment system in drupal (1)
    core optional modules (1)
    core required modules (2)
    Creating Content in Drupal (1)
    critical path (1)
    cron (1)
    cron in drupal (1)
    cron job (1)
    cron job in drupal (1)
    Dashboard module (1)
    database (1)
    database in drupal (1)
    diff (1)
    drupal (41)
    drupal 8 (1)
    drupal and php (1)
    drupal argument (1)
    drupal authcache (1)
    drupal boost (1)
    drupal breadcrumbs (1)
    drupal cache (1)
    drupal child (1)
    drupal cms (2)
    drupal comment (1)
    drupal configuration (1)
    Drupal customization (1)
    drupal developer (2)
    drupal developer interview questions (1)
    drupal drush (1)
    drupal event handling (1)
    Drupal Features (1)
    Drupal Flow (1)
    drupal hook (1)
    drupal hooks (1)
    drupal interview (2)
    drupal interview question (4)
    drupal interview questions (8)
    drupal interview questions and answers (3)
    drupal memcache (1)
    drupal menu system (1)
    Drupal Modules (1)
    drupal node (1)
    drupal panels (1)
    drupal parent (1)
    drupal path (1)
    drupal project (1)
    drupal region (1)
    drupal render array (1)
    drupal search (2)
    drupal SEO modules (2)
    drupal sites (1)
    drupal software engineer interview (1)
    drupal technical interview (1)
    drupal technical interview questions (2)
    drupal theme (2)
    drupal themes (1)
    drupal triggers (1)
    drupal urls (1)
    drupal user (2)
    drupal versions (1)
    drupal vs joomla (2)
    drupal website (1)
    drupalcon (1)
    druplicon (1)
    drush (1)
    features (2)
    files in a drupal theme (1)
    git (1)
    git in drupal (1)
    git reference (1)
    gnu licenses (1)
    good drupal sites (1)
    hook drupal (1)
    hooks in drupal (1)
    installation (1)
    installing drupal themes (1)
    interview (11)
    interview questions (6)
    interview questions and answers (2)
    joomla (1)
    joomla to drupal (1)
    menu (1)
    mobile (1)
    module (2)
    modules (4)
    nodes (1)
    Open source software (1)
    patch (2)
    PDO (1)
    permission (1)
    permissions in drupal website (1)
    persmission (1)
    php (1)
    php based cms (1)
    php data objects (1)
    porting (1)
    psd (1)
    psd file (1)
    questions (6)
    questions and answers (2)
    region (1)
    regions (1)
    render array (1)
    role (1)
    search system (1)
    search system in drupal (1)
    social networking (1)
    taxonomy (1)
    technical (8)
    terminology (1)
    themes (1)
    unix scripting (1)
    URL aliases in Drupal (1)
    videos (1)
    views module (1)
    writing a drupal module (1)
 
Simple template. Powered by Blogger. 
 
 
 
----
                                                                     
                                                                     
                                                                     
                                             
1. module development for drupal 7. 
   hooks: it allows modules to interact with drupal core. 
   hook_menu:to make the pages in drupal we use it.
 
2.  devel module detail :->                                                                                        download devel module from url given below.
http://drupal.org/project/devel
3  now enable the devel module from admin panel.                                                                admin->modules->devel
    now go to site & check on my account or any user account.                                                           there will be option of devel now click on then click on icon then it will show detail of user object in load &  render stage.                                                                                   & also show node detail.& this container is called krumo.                                                  now open structure->blocks                                                                                   put development into  sidebar ist 
execute php also                                                                                                                                                           execute php is to run the php code directly.check it by writing echo "hello" & click execute
 empty cache to empty caching directly.                                                                                  you can write the following code to check its functionality.                               
global $user;
print_r($user);
4.  now create a folder test & put it into sites/all/modules.& make two files test.info & test.module file & write the code given below in test information file.never write the closing tag ofphp in info 
&  module file according to drupal standards.
<?php
/**
name = test
description = test module
package = test modules
core = 7.x
 
files[] = test.module
5.  now write the code given below in test.module file.
 function test_init()
 {
  global $user;
  print_r($user);
  
 }
6.  now enable this module & check in frontend.as we enable a module its coding output appears to whole of site.in this we are using hook->init()                                                                           hook(we will use module name) 
init will work for all modules so the data will appear in ist page of user

dsm is used to put anything on message place 
 dsm('hello','hi');
Now go to devel settings  and enable query log ,display page timeer,memory usage
Now refresh page in front end query will be shown 
time run ,where it will be run,
query in three option there
PAE
P- placeholder
a- actual query
e- explain
click on it and you will get info abt it 
some server show error 
Implement the hook
Now write the code given below in test.module
 function test_permission()
 {
  return array(
  'administer test module'=>array(
  'title'=>t('Administer demo module'),
  'description'=>t('perform admin task')
  )
  
  );
  
 }
 
comments
a)permission is a hook
b)t used for string
title and description put in it
Now clear cache and go to people ->permission and you will see the admin demo module will appear
give it administrater permission and save it 
Now use the hook_node_view search it in api.drupal.org site and you will see the arguments copy it and paste it in the function as given below
 
function test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
 
 }
 
comments:
1)krumo is like container to show the particular node or user detail now check in front end now write the code as gvien below
function test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
  $node->content['test_field']=array(
  '#type'=>'markup',
  '#markup'=>'<p>'.t('this is test').'</p>',
  '#weight'=>-10
  );
  
 }
comments:
a)Now in content part of a node we are taking property and it like type , markup and weight
weight is for to show the position for this content
Now check it in browser
items,theme,properties we take these in array it is drupal standard
 
 
function test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
  $node->content['test_field']=ar
...Show trimmed content
 
 me (Nishant Chawla change)  Jun 30 

 
Re: testingcheck1
Other recipients: 
----   Now to put the content which is added from back end to pages in the front end.Now open page.tpl.php file & remove some html & paste the code as given below. <?php print render($page['content']) ; ?>   comments:- 1)Now check in browser & in fro
1) now to put the content which is added from back end to pages in the front end.now open page.tpl.php file & remove some html & paste the code as given below.

2) comments:-   
              now check in browser & in front page click on link 1 or link 2, then you will see particular page description with which that particular link is related.
  
3) now we will add the menu in page.tpl.php page which was added previously in home page in (page -front.tpl.php) file.so that menu can appear on all pages.
       page--front.tpl.php is used only for home page & page.tpl.php
       is used for all pages.
   now open page.tpl.php & write the code given below in particular content area. we will discuss about it later this code to show the user login in front end.now check it in browser  after clicking on any link.

4)comments:- 
             a) In this           is inbuilt variable of drupal to print title of the page.
             b)title -prefix & suffix also drupal inbuilt variables & these variables are managed from admin panel.
             c) $ messages is used to print messages like any error message or success message.
             d) in$ page ["help"] help in region you can check it in prospect.info file we can add multiple blocks or modules or views to a particular region & this will be discussed later.

5)this is the syntax to print the blocks or modules which are set in help region by admin panel.
        
      Now through login panel you can enter into admin  panel.
 
 
----
 
Now to put the content which is added from back end to pages in the front end.Now open page.tpl.php file & remove some html & paste the code as given below.
<?php print render($page['content']) ; ?>
 
comments:-   
1)Now check in browser & in front page click on link 1 or link 2, then you will see particular page description with which that particular link is related.
  
Now we will add the menu in page.tpl.php page which was added previously in home page in (page--front.tpl.php) file.so that menu can appear on all pages.

page--front.tpl.php is used only for home page & page.tpl.php is used for all pages.

   Now open page.tpl.php & write the code given below in particular content area. we will discuss about it later .This code to show the user login in front end.Now check it in browser  after clicking on any link.

   <?php print render($title_prefix); ?>
        <?php if (!empty($title)): ?><h1 class="title" id="page-title"><?php print $title; ?></h1><?php endif; ?>
        <?php print render($title_suffix); ?>
        <?php if ($tabs): ?><div class="tabs"><?php print render($tabs); ?></div><?php endif; ?>
        <?php if (!empty($messages)): print $messages; endif; ?>
        <?php if (!empty($page['help'])): print render($page['help']); endif; ?>
        <?php if ($action_links): ?><ul class="action-links"><?php print render($action_links); ?></ul><?php endif; ?>
        
        <div id="content-output"> 
          <?php print render($page['content']); ?>
        </div><!-- /#content-output -->
 
comments:- 
             a) In this   $title        is inbuilt variable of drupal to print title of the page.

             b)title -prefix & suffix also drupal inbuilt variables & these variables are managed from admin panel.

             c) $messages is used to print messages like any error message or success message.
             d) In $page ["help"] help in region you can check it in prospect.info file we can add multiple blocks or modules or views to a particular region & this will be discussed later.

 print render($page['help'])

This is the syntax to print the blocks or modules which are set in help region by admin panel.
        
      Now through login panel you can enter into admin  panel.
Now open prospect.info file in sites ->all->themes->prospect folder.
   
   Here you can define more regions like region myblock & can put a custom block or any other block into this particular position. see the code as given below.
regions[myblock] = My Block
 To see the position in admin panel you will have to remove the cache.now create a block in admin panel & give this position to that block & write the code as given below to print a block other things which exists in this position in page--front.tpl.php file & check it in the browser.
now create templates folder in the theme prospect & put the files page--front & page.tpl.php file in templates folder & clear all cache & in templates folder we will keep all the templates files in future & check it in browser.

Now create two files in templates folder page.header.inc & page.footer.inc file. These files are called includes files. In page.header.inc file we will put header part of page & in page.footer.inc footer part of the page.
  now cut header part in page--front.tpl.php or page.tpl.php file & paste it into the page.header.inc & footer part into page.footer inc & 
include these files in page--front.tpl.php & page.tpl.php file by using the code as given below.       
<?php include('page.header.inc'); ?>
<?php include('page.footer.inc'); ?>
 
 
--
 
Now download the html template from the url given below or any html template
http://www.freecsstemplates.org/download/zip/prospect/
Now extract the zip file and open index.html file
Download zen theme & extract it and put it in sites/all/themes folder.now open the extracted folder & there is a folder starter kit copy it & paste it in the following path
sites/all/themes
Now rename this folder as mytheme & open mytheme folder & rename the starter kit.info file to mytheme.info.
There are some important files:
1)template.php:->In this we write the functions related to theme.
2)yourtheme.info:-> In this you will define css,js used in your theme &also regions you can define. regions are like position where content appears.
Now open mytheme.info & rename the name of theme to mytheme it is name of custom theme and include css file in it& keep base theme as zen. now save this file & open admin panel & go to appearance & enable & set as default to your theme.Now if you get any notices that can be resolved by writing error-reporting(o); in settings.php file which exist in following path .Firstly give writable permission to this file.The path is given below sites/default/settings.php. & refresh the page in browser after removing caching. You can remove the caching by using the following path
configuration->performance->clear all cache
Now create page.tpl.php in the template folder in mytheme folder and paste your html and also save the css and images in this mytheme folder and give the basepath to images and css in page.tpl.php file and check it in browser in front end use the base_url as given below
<?php global $base_url; ?>
<?php echo $base_url; ?>
comments:1)$base_url is already defined in the drupal and we will use it to give correct path to images and css
Now open the browser and go to admin panel
Then go to appearance and enable this theme then set it as default and check it in browser
 
Now copy the page.tpl.php and paste it in theme folder and rename it page--front.tpl.php .This file will be for home page or front page.Now Go to admin panel and remove the caching by using the following path
configuration->performance->clear all cache
Now remove some content in page--front.tpl.php and check it in front page and then use url by putting any node url like node/2 after project name .Now you will see the html code of page.tpl.php file. 
 
Now create a menu by following the path Structure ->menus add menu with links and give path to links like node/2 Add content in the project and then find content and copy the node paths like node/3 or node/2 and attach it while creating links
Now copy the machine code of menu like menu-company and now paste the code given below in page--front.tpl.php file .where you want to show the menu
<?php print theme('links', array('links' => menu_navigation_links('menu-company'))); ?> 
<?php print theme('links', array('links' => menu_navigation_links('menu-company'))); ?>

Now check it in browser 
 
For Database connection
Open the file settings.php existing in the following path
project->sites->default->settings.php
In this file you can change the credentials in the following array
 $databases = array ( 'default' => array ( 'default' => array ( 'database' => 'flowers', 'username' => 'root', 'password' => '', 'host' => 'localhost', 'port' => '', 'driver' => 'mysql', 'prefix' => '', ), ), ); 
 
Create a basic page or article in drupal by logging into admin panel click on create content basic page and articles in drupal language is a node and also note down the node id .Now to print a particular node to a particular page in page.tpl.php and use the following code in drupal where 21 is node id . 
   $nodedetail=node_load(21);
echo "<pre>";print_r($nodedetail);
comment:print_r we are using to print the array .Now you can use these values in any page by using the following syntax
<?php echo $nodedetail->title; 
echo $nodedetail->body[und][0][value];

?>

    Now To make urls user friendly you will have to enable the rewrite module if using wamp server then open apache.
     Apache -> apache modules & enable rewrite module & restart the wamp server.Now login with admin panel & go to configuration.
     Configuration ->  clean urls & enable clean urls & save configuration.Now you will see the url & these are user friendly now.
                                          
Module development for drupal 7. 
   hooks: it allows modules to interact with drupal core. 
   hook_menu:to make the pages in drupal we use it.
 

  devel module detail :->                                                                                        download devel module from url given below.
http://drupal.org/project/devel
  Now enable the devel module from admin panel.                                                                admin->modules->devel
    Now features of devel module will be added to admin panel
now create a folder test & put it into sites/all/modules.& make two files test.info & test.module file & write the code given below in test information file.never write the closing tag ofphp in info 
&  module file according to drupal standards.
<?php
/**
name = test
description = test module
package = test modules
core = 7.x
 
files[] = test.module
5.  now write the code given below in test.module file.
 function test_init()
 {
  global $user;
  print_r($user);
  
 }
6.  now enable this module & check in frontend.as we enable a module its coding output appears to whole of site.in this we are using hook->init()                                                                           hook(we will use module name) 
init will work for all modules so the data will appear in ist page of user


Implement the hook
Now write the code given below in test.module
 function test_permission()
 {
  return array(
  'administer test module'=>array(
  'title'=>t('Administer demo module'),
  'description'=>t('perform admin task')
  )
  
  );
  
 }
 
comments
a)permission is a hook
b)t used for string
title and description put in it
Now clear cache and go to people ->permission and you will see the admin demo module will appear
give it administrater permission and save it 
we will use hook_menu in this hook_menu is used to do page callbacks
 
 
 
 
 
 
 
     Now To make urls user friendly you will have to enable the rewrite module if using wamp server then open apache.
     Apache -> apache modules & enable rewrite module & restart the wamp server.Now login with admin panel & go to configuration.
     Configuration ->  clean urls & enable clean urls & save configuration.Now you will see the url & these are user friendly now.

   Theme integration 3
  Now create two files in templates folder.
   
    1)Page.header.inc
    
    2)Page.footer.inc
 Now cut header part from Page.tpl.php file & paste it in page.header.inc file & cut footer part from page.tpl.php file & paste it in page.footer.inc.Now save page.tpl.php & check in browser & write the code given below to page.tpl.php instead of header part to include header portion.
<?php include('page.header.inc'); ?>
Now paste the given below code in page.tpl file instead of footer part to include footer portion & now check it in browser.
<?php include('page.footer.inc'); ?>
(Now front page & clear caching)
 Now open page.tpl.php file & remove the content area & replace the code from the code as given below.
 <?php print render($page['content']); ?>
Comments : render ($page['content']) is the drupal syntax & it will print the content which lies in the content region. By default modules data or any type of content appears in the content region.
  Now we want to show user login form on the site. user login comes on the user/login in drupal. so apply this link in the header portion of theme & now check in browser. 
         The login form will appear in this link. now click on this link & login in admin panel. you can use two browsers-one for admin panel & another for front end site.
    By default ID of admin is one that appears in url.
 
            
                                             
Module development for drupal 7. 
   hooks: it allows modules to interact with drupal core. 
   hook_menu:to make the pages in drupal we use it.
 

  devel module detail :->                                                                                        download devel module from url given below.
http://drupal.org/project/devel
  Now enable the devel module from admin panel.                                                                admin->modules->devel
    Now features of devel module will be added to admin panel
now create a folder test & put it into sites/all/modules.& make two files test.info & test.module file & write the code given below in test information file.never write the closing tag ofphp in info 
&  module file according to drupal standards.
<?php
/**
name = test
description = test module
package = test modules
core = 7.x
 
files[] = test.module
*/
5.  now write the code given below in test.module file.
 function test_init()
 {
  global $user;
  print_r($user);
  
 }
6.  Now enable this module & check in frontend.as we enable a module its coding output appears to whole of site.in this we are using hook->init()                                                                           hook(we will use module name) 
init will work for all modules so the data will appear in ist page of user


Implement the hook
Now write the code given below in test.module
 function test_permission()
 {
  return array(
  'administer test module'=>array(
  'title'=>t('Administer demo module'),
  'description'=>t('perform admin task')
  )
  
  );
  
 }
 
comments
a)permission is a hook
b)t used for string
title and description put in it
Now clear cache and go to people ->permission and you will see the admin demo module will appear
give it administrater permission and save it 
 
Now we will create a new page in the templates folder.copy paste page.tpl.php in the templafolder & rename it as with the page name like page about.tpl.php & do same changes in the content part.
   Now open your any custom module & copy paste the code as given below in the module file for example-weare using test module then paste the code in test.module file.
function test_menu(){        
        $items['about'] = array(
        'title' => 'about us',
        'description' => 'About us',
        'page callback' => 'aboutus_output',
        'access callback' => TRUE,
        'type' => MENU_NORMAL_ITEM, 
        );
         return $items; 
    }
Comments: 
   a)In this we are using hook menu.it is used to do modifications in core links of drupal create a link of about & in page call back we call a function that will return page name.
   b) We will take type of link as menu normal items because here is a simple creation of link.
   c)access call back true means this link will be accessed by anyone like anonymous user,authenticated user & admin user.
    The given below is the function which is called on page callback.
    function aboutus_output(){ 
      return 'about'; 
    }
Now copy & paste the code given below in test.module file.in this we will assign the page about to the theme & now remove the cache & check about page in the front end. 

    function test_theme() { 
      $themes = array (
        'about_template' => array(
        'template' => 'about', // your template file called page--about.tpl.php
        'arguments' => array(), 
        ),
      ); 
    return $themes; 
}
Now we will install devel admin menu module to easy access the features of admin panel.Now download the module from the given below url by doing search & enable it in the modules & clear cache. Now you will be able to clear the cache easiely by using the admin menu & by clicking the link flush all cache by mouse over on home.
https://drupal.org/project/devel
https://drupal.org/project/admin_menu
 

 
 

 
---------
- show quoted text -
                                                                      
                                                                     
                                                                     
                                             
1. module development for drupal 7. 
   hooks: it allows modules to interact with drupal core. 
   hook_menu:to make the pages in drupal we use it.
 
2.  devel module detail :->                                                                                        download devel module from url given below.
http://drupal.org/project/devel3  now enable the devel module from admin panel.                                                                admin->modules->devel
    now go to site & check on my account or any user account.                                                           there will be option of devel now click on then click on icon then it will show detail of user object in load &  render stage.                                                                                   & also show node detail.& this container is called krumo.                                                  now open structure->blocks                                                                                   put development into  sidebar ist execute php also                                                                                                                                                           execute php is to run the php code directly.check it by writing echo "hello" & click execute empty cache to empty caching directly.                                                                                  you can write the following code to check its functionality.                               
global $user;
print_r($user);4.  now create a folder test & put it into sites/all/modules.& make two files test.info & test.module file & write the code given below in test information file.never write the closing tag ofphp in info 
&  module file according to drupal standards.
<?php/**name = test
description = test module
package = test modules
core = 7.x
 
files[] = test.module5.  now write the code given below in test.module file.
 function test_init()
 {
  global $user;
  print_r($user);
  
 }6.  now enable this module & check in frontend.as we enable a module its coding output appears to whole of site.in this we are using hook->init()                                                                           hook(we will use module name) 
init will work for all modules so the data will appear in ist page of user
dsm is used to put anything on message place  dsm('hello','hi');Now go to devel settings  and enable query log ,display page timeer,memory usage
Now refresh page in front end query will be shown time run ,where it will be run,
query in three option therePAE
P- placeholder
a- actual query
e- explainclick on it and you will get info abt it 
some server show error Implement the hook
Now write the code given below in test.module function test_permission()
 {
  return array(
  'administer test module'=>array(
  'title'=>t('Administer demo module'),
  'description'=>t('perform admin task')
  )
  
  );
  
 }
 
commentsa)permission is a hook
b)t used for string
title and description put in itNow clear cache and go to people ->permission and you will see the admin demo module will appeargive it administrater permission and save it Now use the hook_node_view search it in api.drupal.org site and you will see the arguments copy it and paste it in the function as given below function test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
 
 }
 
comments:
1)krumo is like container to show the particular node or user detail now check in front end now write the code as gvien belowfunction test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
  $node->content['test_field']=array(
  '#type'=>'markup',
  '#markup'=>'<p>'.t('this is test').'</p>',
  '#weight'=>-10
  );
  
 }comments:
a)Now in content part of a node we are taking property and it like type , markup and weight
weight is for to show the position for this contentNow check it in browser
items,theme,properties we take these in array it is drupal standard  
- show quoted text -
function test_node_view($node, $view_mode, $langcode)
 {
  krumo($node);
  
  $node->content['test_field']=array(
  '#type'=>'markup',
  '#markup'=>'<p>'.t('this is test').'</p>',
  '#weight'=>-10
  );

  $node->content['demo_list']=array(
  '#items'=>array('green','blue','yellow','red'),
  '#theme'=>'item_list',

  '#markup'=>'<p>'.t('this is test').'</p>',
  '#weight'=>-10
  );
 
 }

secure code video
sanitization function to secure video
1)checkplain($text)
2)check_markup($markup)  it will check filtered html or some special tags
3)check_url
4 t()
5 drupal_email
6 drupal forms  : you should use database api use like db_merge
check sanitization function on drupal site
overview of drupal menu system
we will use hook_menu in this hook_menu is used to do page callbacks
 
 
 
 
 
 
 done
 
 
 
 
----------
 
 
 