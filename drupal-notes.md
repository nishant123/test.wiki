


Page 1
Drupal Installation 

Step 1:
Download drupal from drupal.org and extract it and put it in www folder of wamp or in linux /var/www/ 
(In linux system you will have to provide the permission to this project)
Now Open drupal(project name)->sites->default
Copy default.settings.php and paste it here and rename it as settings.php and now install the drupal and create a database and give the database name while installation and username and password of mysql (like username:root and password is blank)
Now give site name,site email address,username and password of admin panel.Remember this username and password it will be used in future.Now visit your site

Page 2
Content Creation and Theme Integration

Step 2:
After login into admin panel. Now click on create content Now create a basic page like welcome and put content in it if you will create a link in the (menu link option) like welcome only then this page link will appear .(Now checked the link provide a menu link )Now save it and check at browser welcome will appear at upside.Like this you can create as many pages as much you want. 

Step 3:
Now open the admin panel by logging in and Go to appearance enable the theme and set any theme as default for front end and you can set the different theme for admin panel set the garland theme for admin panel option is as given below .Now check it at browser theme for front end and for admin panel it will be changed.Now change it to previous ones. 

Step 4:
Download the theme from the url given below http://drupal.org/project/ninesixtyrobots Now extract the theme and open the folder in your project sites ->all ->themes and paste the theme in the given path.Now open the admin panel by logging in and Go to appearance enable this theme and set this theme as default for front end .Now check it at browser theme for front end.Now change it to previous ones. 

Page 3
Custom Theme Integration-Part1

Download zen theme from the given url or by searching in google & extract it 
and put it in (your project)/sites/all/themes folder.
https://drupal.org/project/ZEN
Now open the extracted folder & there is a folder starter kit copy it & paste it in the following path
(your project)/sites/all/themes
Now rename this folder as mytheme & open mytheme folder & rename the starter kit.info file to mytheme.info
There are some important files:
1)template.php:->In this we write the functions related to theme.
2)mytheme.info:-> In this you will define css,js used in your theme &also regions you can define. Regions are like position where content appears. Now open mytheme.info & rename the name of theme to mytheme it is name of custom theme and include css file in it& keep base theme as zen.
Now save this file & open admin panel & go to appearance & enable & set as default to your theme.
Now if you get any notices that can be resolved by writing error-reporting(o); in settings.php file which exist in following path .
Firstly give writable permission to this file (in case of linux).The path is given below 
sites/default/settings.php
Now refresh the page in browser after removing caching. You can remove the caching by using the following path
go to admin panel 
configuration->performance->clear all cache
Now create page.tpl.php in the template folder in mytheme folder
Now copy paste the code given below in page.tpl.php and check in browser
<?php global $base_url; ?>
<?php echo $base_url;die; ?>

comments:1)$base_url is a drupal keyword defined in the drupal and it gives the baseurl of site. 


Page 4
Custom theme integration-Part2
 

Now we will use the $base_url to give correct path to images and css. 
Now remove the code given below from page.tpl.php file
<?php echo $base_url;die; ?>

Now download the html template from the url given below or any html template
http://templated.co/affinity/download
Now paste your html in page.tpl.php file and also save the css and images in this mytheme folder and give the basepath by using the $base_url global variable to images and css in page.tpl.php file and check it in browser in front end use the base_url as given below.
Now open the browser and go to admin panel.
Then go to appearance and enable this theme then set it as default and check it in browser.

Page 5
Now create two files in templates folder.
1)Page.header.inc
2)Page.footer.inc
Check header part and footer part by removing code in page.tpl.php.
Now cut header part from Page.tpl.php file & paste it in page.header.inc file & cut footer part from page.tpl.php file & paste it in page.footer.inc.Now save page.tpl.php & check in browser & write the code given below to page.tpl.php instead of header part to include header portion.
<?php include('page.header.inc'); ?>

Now paste the given below code in page.tpl file instead of footer part to include footer portion & now check it in browser.
<?php include('page.footer.inc'); ?>


..

Page 6
Front page file

 
Now copy the page.tpl.php and paste it in theme folder and rename it page--front.tpl.php .This file will be for home page or front page.Now Go to admin panel and remove the caching by using the following path
configuration->performance->clear all cache

comments:-
Now remove some content in page--front.tpl.php and check it in front page and you will see html of page--front.tpl.php file and Now use url by putting any node url like node/2 after project name .Now you will see the html of page.tpl.php file on browser.

Now to show the content which is added from back end to pages in the front end.Open page.tpl.php file & remove some html Or middle content of html & paste the code as given below.
<?php print render($page['content']) ; ?>
 
Page 7
Menu Creation

Now create a menu by following the path Structure ->menus add menu with links and give path to links like node/2 Add content in the project and then find content and copy the node paths like node/3 or node/2 and attach it while creating links
Now copy the machine code of menu like menu-company and now paste the code given below in page--front.tpl.php file .where you want to show the menu
<?php print theme('links', array('links' => menu_navigation_links('menu-company'))); ?> 
<?php print theme('links', array('links' => menu_navigation_links('menu-company'))); ?>

Now check it in browser 
 
Page 8.0

Now we want to show user login form on the site. user login comes on the user/login in drupal. so apply this link in the header portion of theme & now check in browser. 
         The login form will appear in this link. now click on this link & login in admin panel. you can use two browsers-one for admin panel & another for front end site.
    By default ID of admin is one that appears in url.





Page 8.1
Login panel

Now open page.tpl.php & write the code given below in particular content area Or replace middle content with it. This code is to show the user login in front end.Now check it in browser  after clicking on any link.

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
             d) In $page ["help"] help in region you can check it in mytheme.info file we can add multiple blocks or modules or views to a particular region & this will be discussed later.
             e) print render($page['help'])
This is the syntax to print the blocks or modules which are set in help region by admin panel.
     Now through login panel you can enter into admin  panel.
     
     
    
    
Page 9
Database connection

Open the file settings.php existing in the following path
project->sites->default->settings.php
In this file you can change the credentials of database in the following array
 $databases = array ( 'default' => array ( 'default' => array ( 'database' => 'flowers', 'username' => 'root', 'password' => '', 'host' => 'localhost', 'port' => '', 'driver' => 'mysql', 'prefix' => '', ), ), ); 
Page 10
Custom regions
      
Now open mytheme.info file in sites ->all->themes->mytheme folder.
   
   Here you can define more regions like region myblock & can put a custom block or any other block into this particular position. see the code as given below.
regions[myblock] = My Block
 To see the position in admin panel you will have to remove the cache.now create a custom block in admin panel & give this position to that block & write the code as given below to print a block  which exists in this position in page--front.tpl.php file & check it in the browser.
<?php  print render($page['myblock']); ?>

Page 11
Print a node

Create a basic page or article in drupal by logging into admin panel click on create content basic page and articles in drupal language is a node and also note down the node id .Now to print a particular node to a particular page in page.tpl.php and use the following code in drupal where 21 is node id . 
   $nodedetail=node_load(21);
echo "<pre>";print_r($nodedetail);
comment:print_r we are using to print the array .Now you can use these values in any page by using the following syntax
<?php echo $nodedetail->title; 
echo $nodedetail->body[und][0][value];

?>

Page 12
User friendly url

Now To make urls user friendly you will have to enable the rewrite module if using wamp server then open apache.
     Apache -> apache modules & enable rewrite module & restart the wamp server.Now login with admin panel & go to configuration.
     Configuration ->  clean urls & enable clean urls & save configuration.Now you will see the url & these are user friendly now.




Page 13
Create Custom content type

How to create content type :
  In this content type means type of content you want to put like we want to create a content type of newsletter.In this we will take following fields
   1)Title
   2)body
   3)author name
   4)News publish date
   5)author email
   go to structure ->go to admin panel now go to content type & add a content type as Newsletter & add fields as given above.Title body already exists.we will consider title as news title & body as description of newsletter & add other fields in it.
 Now go to content and then new content & put 2 or 3 new content or data of newsletter content type and then check it .You can find content of newsletter type by following steps
 1) Click on find content and
 2)filter content with newsletter type .
 
 
Page14
Create a view

 Now to display the list of this particular content type we will use views.Download module views & put it into sites/all/modules folder & enable it.For this you need tools module.download it & also enable it.
Now create a view.go to admin panel then structure-> views -> create a view
     Select content type as newsletter & save it.It will create the link  automatically also like newsletter. Now save this view & now you can see this content of newsletter type in frontend by using newsletter link.
     
     
Page15
Contributed Module

  Download devel module from url given below.
http://drupal.org/project/devel
  Now enable the devel module from admin panel.
  admin->modules->devel
  Now features of devel module will be added to admin panel

Page 16
Custom Module Creation

hooks: it allows modules to interact with drupal core.

Now create a folder test & put it into sites/all/modules.& make two files test.info & test.module file & write the code given below in test information file.never write the closing tag of php in info &  module file according to drupal standards.

<?php
/**
name = test
description = test module
package = test modules
core = 7.x
 
files[] = test.module

Now write the code given below in test.module file.
<?php
 function test_init()
 {
  global $user;
  print_r($user);
  
 }
 
Now enable this module & check in frontend.as we enable a module its coding output appears to whole of site.in this we are using hook_init().
hook(we will use module name) 
init will work for all modules so the data will appear in ist page of user.

Page 17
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
b)t used for string and it is drupal keyword
title and description we put in it
Now clear cache and go to people ->permission and you will see the admin demo module will appear
give it administrater permission and save it.


Page 18

 
Now we will create a new page in the templates folder.copy paste page.tpl.php in the templafolder & rename it as with the page name like page about.tpl.php & do some changes in the content part.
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

Now remove caching and check about page by using url
(your project)/about
http://localhost/drupal/about

Page 19


done

