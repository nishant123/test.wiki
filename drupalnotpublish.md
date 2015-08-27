1)Now check in browser & in front page click on link 1 or link 2, then you will see particular page description with which that particular link is related.

                                       
                                                                        download devel module from url given below.
http://drupal.org/project/devel3  now enable the devel module from admin panel.                                                                admin->modules->devel
    now go to site & check on my account or any user account.                                                           there will be option of devel now click on then click on icon then it will show detail of user object in load &  render stage.                                                                                   & also show node detail.& this container is called krumo.                                                  now open structure->blocks                                                                                   put development into  sidebar ist execute php also                                                                                                                                                           execute php is to run the php code directly.check it by writing echo "hello" & click execute empty cache to empty caching directly.                                                                                  you can write the following code to check its functionality.                               
global $user;
print_r($user);

                      
dsm is used to put anything on message place  dsm('hello','hi');Now go to devel settings  and enable query log ,display page timeer,memory usage
Now refresh page in front end query will be shown time run ,where it will be run,
query in three option therePAE
P- placeholder
a- actual query
e- explainclick on it and you will get info abt it

Now we will install devel admin menu module to easy access the features of admin panel.Now download the module from the given below url by doing search & enable it in the modules & clear cache. Now you will be able to clear the cache easiely by using the admin menu & by clicking the link flush all cache by mouse over on home.
https://drupal.org/project/devel
https://drupal.org/project/admin_menu

Now use the hook_node_view search it in api.drupal.org site and you will see the arguments copy it and paste it in the function as given below function test_node_view($node, $view_mode, $langcode)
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
 