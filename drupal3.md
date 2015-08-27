To back up and restore the database using drupal module
Download Backup and migrate module from the url given below
https://www.drupal.org/project/backup_migrate
Now put it into sites/all/modules and enable it. Now click on configure option of this module after that click on backup now .It will save the database backup file of your current project.
Now go to the project where you want to restore this database. Follow same process as given above to put and enable the backup migrate module.

After click on configure of module click on restore option and follow the following steps
1)keep copy of your current database as back up purpose
2)Select restore from an uploaded file
3)Browse the backup file and click on Restore now option
4)After restoring database click on flush all cache. Now database is restored.

Create forms using webform modules
Download the webform module using the url given below.

https://www.drupal.org/project/webform
Now put the module in sites/all/modules and enable it from admin panel.

Now go to webform module and select permission and give all permission to perform all actions on to administration and save it.
Now click on configure option of webform module. You can set the settings here like default emails also.

Now create a content type like feedback and enable the webform functionality option in the last.
Now create a content of content type feedback and keep only one field like title in this content type and put value as feedback form. Also set url alias as feedback and save it.
Now go to webform options of content feedback and you can add fields of textfield and text area type like name,email and message and save it.
You can add conditional statement if you want . Also you can set email settings like after submission of feedback form admin should get email with email format as given below.
Now clear all the cache and check the feedback form on the feedback url.
How to export and import taxonomy
Taxonomy is having vocabulary under which you can add terms and you can use these terms in your node as a field.
Now create a vocabulary or in ubercart catalog vocabulary is already exist. Go to vocabulary from following path
structure->taxonomy
In catalog taxonomy click list terms and you can add terms or categories like electronics and refrigerator.

Now download module taxonomy_csv and put it into sites/all/modules and enable it.


https://www.drupal.org/project/taxonomy_csv
Now go to following path
structure->taxonomy
click on csv export tab in tabs.
Select vocabulary you want to export.
Select Hierarical tree structure.

Now it will be stored in form of csv file. Now put taxonomy module and enable it in the project in which you want to import taxonomy.

Now in project you want to import taxonomy click on csv import and follow the following steps.
1)Select type of structure as simple tree(in what do you want to import option)
2)Select "where are items to import" option and select "In a local file " and browse exported
file of csv.
3)Select which vocabulary option and select vocabulary name in dropdown to import
4)Select "where a term exist" option in left side and set "update it and merge fields option ".
5)Click on import.
6)Now you can verify it by following steps
structure->Taxonomy->Select vocabulary list terms option.

How to export and import nodes
Download the node_export module from the given url.
https://www.drupal.org/project/node_export
Now enable the node export module and do clear all cache .
 Now go to content and then select the particular node now in update option dropdown select the node export option and click on update button
Now copy the exported code in text file or click on download file to get it in form of file.
Now open another project in which you want to import these nodes.
Put the node_export module in this project also and enable it.
 Now go to content and then select add content option and then select node:import/export option. 
 Now click on upload file. Now upload the file or paste the exported code in paste code section.
 And click on import button. Now you can check the node is imported in the content section.
 You can check it after clicking on content tab.

Next
How to add schema of table in database using hook_schema
Consider general is a custom module and we will write a file general.install and write the code given below in that.



<?php 
/**
 * Implements hook_schema().
 */
function general_schema() {
  $schema = array();
  $schema['termviewcount'] = array(
    'description' => 'The count views of term for every user.',
    'fields' => array(
      'id' => array(
        'description' => 'The unique ID.',
        'type' => 'serial',
        'unsigned' => TRUE,
        'not null' => TRUE,
      ),
      'tid' => array(
        'description' => 'The term ID.',
        'type' => 'int',
        'unsigned' => TRUE,
        'not null' => TRUE,
      ),
      'tidcount' => array(
        'description' => 'The term ID count.',
        'type' => 'int',
        'unsigned' => TRUE,
        'not null' => TRUE,
      ),
     
    ),
    'primary key' => array('id'),     
  );
  return $schema;
}

This is syntax of drupal to add the table in the database while enabling of a module

comments:
a)In this termviewcount is table name.
b)id,tid,tidcount are fields of the table of type int.
c)In this id field is a primary key.

Now save it and enable this module in admin panel and check the database of this project. You will see termviewcount table is created. Now disable this module you will see termviewcount table is not removed yet. Now select this module and click on uninstall option given with "list" option. Now after uninstalling this module check in database you will see this table is removed.




Code to alter the menu link containing taxonomy/term in link is given below. Write
this code in template.php file. This is the preprocess of menu link alter.










function mytheme_preprocess_menu_link(&$variables) {
  if (strpos($variables['element']['#href'], 'axonomy/term')) {
    $taxonomyarr= explode('taxonomy/term',$variables['element']['#href']);
    $variables['element']['#href']= 'catalog'.$taxonomyarr[1];
  }
}

8


<a class="colorbox-inline" href="?width=500&height=500&inline=true#id-of-content">Link to click</a>

<div style="display: none;">
<div id="id-of-content">What ever content you want to display in a Colorbox.</div>
</div>

9
function lc3_clean_preprocess_page(array &$vars) {
  
  if(arg(0) == 'catalog') {
    if(arg(1) !='' ) {
      preprocessterm(arg(1));
    }
  }
done