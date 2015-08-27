Step 1:
Download drupal from drupal.org and extract it and put it in www folder of wamp or in linux /var/www/ 
(In linux system you will have to provide the permission to this project)
Now Open drupal(project name)->sites->default
Copy default.settings.php and paste it here and rename it as settings.php and now install the drupal and create a database and give the database name while installation and username and password of mysql (like username:root and password is blank)
Now give site name,site email address,username and password of admin panel.Remember this username and password it will be used in future.Now visit your site


Step 2:
After login into admin panel. Now click on create content Now create a basic page like welcome and put content in it if you will create a link in the (menu link option) like welcome only then this page link will appear .(Now checked the link provide a menu link )Now save it and check at browser welcome will appear at upside.Like this you can create as many pages as much you want. 

Step 3:
Now open the admin panel by logging in and Go to appearance enable the theme and set any theme as default for front end and you can set the different theme for admin panel set the garland theme for admin panel option is as given below .Now check it at browser theme for front end and for admin panel it will be changed.Now change it to previous ones. 

Step 4:
Download the theme from the url given below http://drupal.org/project/ninesixtyrobots Now extract the theme and open the folder in your project sites ->all ->themes and paste the theme in the given path.Now open the admin panel by logging in and Go to appearance enable this theme and set this theme as default for front end .Now check it at browser theme for front end.Now change it to previous ones. 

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

Custom theme integration-Part2
 

Now we will use the $base_url to give correct path to images and css. 
Now remove the code given below from page.tpl.php file
<?php echo $base_url;die; ?>

Now download the html template from the url given below or any html template
http://templated.co/affinity/download
Now paste your html in page.tpl.php file and also save the css and images in this mytheme folder and give the basepath by using the $base_url global variable to images and css in page.tpl.php file and check it in browser in front end use the base_url as given below.
Now open the browser and go to admin panel.
Then go to appearance and enable this theme then set it as default and check it in browser.


Now create two files in templates folder.
1)Page.header.inc
2)Page.footer.inc
Check header part and footer part by removing code in page.tpl.php.
Now cut header part from Page.tpl.php file & paste it in page.header.inc file & cut footer part from page.tpl.php file & paste it in page.footer.inc.Now save page.tpl.php & check in browser & write the code given below to page.tpl.php instead of header part to include header portion.
<?php include('page.header.inc'); ?>

Now paste the given below code in page.tpl file instead of footer part to include footer portion & now check it in browser.
<?php include('page.footer.inc'); ?>

done

