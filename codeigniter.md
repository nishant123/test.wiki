
Page 1
Basics of codeigniter

Model view controller
Model:This is used to do interaction with database (like we put the mysql queries in it)
View is used for presentation
Controller is used for business logic.Controller is in b/w view and model
Download the code igniter code from website www.codeigniter.com put the whole code after unzipping in a folder .And name it ci ci is the folder name and put this folder in the www directory of wamp server.
Now open the (folder)project->application->you will see 3 folders
1)controllers->we keep controller files
2)views->we keep presentation file in it 
3)models->we keep the files where we have to write the queries 
Now make Controllers->site.php file


Page 2
Calling controller default function by url

Now write the code in site.php


<?php
class site extends  CI_Controller
{
    
    function index()
    {
        
        echo "hello";
    }
   
}
 
?>

Comments:
a)(In the ist line) class site extends CI_Controller (the name of the class must be same as the name of page and we have to inherit the properties of ci_controller class in it.
b) function index()
if we put the index function then we do not need to put the name of page in the browser like index.php
http://localhost/ci/index.php/site/
we put index.php we will discuss it later
the hello will be printed.


Page 3
Calling controller function by url

Open this project in the browser by using url given below after starting wampserver.
http://localhost/ci/index.php/site/

Now write the code given below in site.php 

<?php
class site extends  CI_Controller
{       function index()
    {
              echo "hello";
    }
    function about()    {
        echo "hi hello how r u";       
    }    
}
 
?>

Comments:
a)Now make a function about and write the code in this and save it 
b)Now to run this code go to front end 
http://localhost/ci/index.php/site/about/
hi hello how r u will appear on the screen so this is the way to show the output.
c)site/index will be called automatically on the following url you do not need to write index.
http://localhost/ci/index.php/site/

Page 4

Calling another function by url

Open this project in the browser by using url given below after starting wampserver.
http://localhost/ci/index.php/site/

Now write the code given below in site.php 



<?php
class site extends  CI_Controller
{   
    function index()
    {       
        echo "hello";
    }
    function about()
    {        echo "hi hello how r u";        
    }
        function dosomething()
    {        echo "hi do something";
            }
    
}
 
?>



Comments:
a)Now write dosomething function and call it at front side 
http://localhost/site/dosomething

Never put _(underscore ) in front of a function it will not work like _about never put it.

page 5

Creating and loading view file


Now we are making a view file for the presentation 
Views->home.php
write the text given below in the file home.php.

my view has been loaded successfully

Now write the code given below in controllers->site.php

<?php
class site extends  CI_Controller
{    
    function index()
    {       
        $this->load->view('home');
    }       
}
?>


Comments:
a)Now $this->load->view('home');
this is used to load the view and pass the name of presentation page in it like pass home in it now in browser check 
http://localhost/ci/index.php/site/ 
you will see the results like the text written on browser (my view has been loaded successfully.)

Page6

Pass value from controller to view

Open this project in the browser by using url given below after starting wampserver.
http://localhost/ci/index.php/site/

Now write the code given below in site.php 


<?php
class site extends  CI_Controller
{
    
    function index()
    {
        $data['myvalue']="some string";
                $data['anothervalue']="another string";
 
        
        $this->load->view('home',$data);
    }
       
}
 
?>


Comments:
a)Now to pass the value from controller to the view file we uses $data we will store and we will pass this value to the view home by using the following statement
$this->load->view('home',$data);

Page 7

Print value in view file

Open this project in the browser by using url given below after starting wampserver.
http://localhost/ci/index.php/site/

Now write the code given below in site.php 


In views/home.php


<?php echo $myvalue; ?>
<?php echo $anothervalue; ?>

Comment
a)Now we will get the value by using echo command as given above.


Page 8

Creating another view file


Now open the file as path given

Controllers/site.php 


Now write the code as given below in this file.

<?php
class site extends  CI_Controller
{
    
    function index()
    {
        $data['myvalue']="some string";
                $data['anothervalue']="another string";
 
        
        $this->load->view('home',$data);
    }
    function about()
    {
            $this->load->view('about');
 
    }    
}
 
?>


Comments:
a)Now you will write function about and load the new page on this function now in browser when you will write the url then the layout page will appear see the url given below.
http://localhost/ci/index.php/site/about

Page 9

Settings in codeigniter 

Now istly open 
Application->config->autoload.php and here you can change some configuration
Now on line no 54 change the code given
Previous code
$autoload['libraries'] = array('');
Changed code
$autoload['libraries'] = array('database');
Now on line no 66 
Previous code
$autoload['helper'] = array('');
Changed code
$autoload['helper'] = array('url');
Now open file application->config->config.php on line no 17 
Previous code
$config['base_url'] = ‘';
Changed code
$config['base_url'] = 'http://localhost/ci/';
Now open file 
Application->config->routes.php now on line no 41 change the following code
Previous code
$route['default_controller'] = "welcome";
Changed code
$route['default_controller'] = "site";
Now you can see in browser paste the given link in the browser
http://localhost/ci/
here the index function of controller site will work

Page 10
Database setting and model implementation

Now we will interact with the database make a database testcodeigniter and table mytable with field id,firstname,lastname and insert values in the table now we will use the models to interact with the database.
Open file application->config->database.php
Now at line number 51 or where database settings exists write the following and save it
$db['default']['hostname'] = 'localhost';
$db['default']['username'] = 'root';
$db['default']['password'] = '';
$db['default']['database'] = 'testcodeigniter';

Create a file mymodel.php on following path
application->models->mymodel.php

Now open models/mymodel.php and write the following code in it. 

<?php
 class mymodel extends CI_Model
{
    function getallmodel()
    {
        $q=$this->db->get('mytable');
        if($q->num_rows()>0)
        {
            foreach($q->result() as $row)
            {
                $data[]=$row;
            }
                return $data;
        }
      
    
    }
    
}
 
?>

Comments:
a)In this mymodel class is there and it inherits the properties of ci_model class 
b)Now make a function getallmodel and make a query.
$q=$this->db->get('mytable','desc');
Mytable is the table name and desc is parameter we are passing.
c) if($q->num_rows()>0)
this function will return the rows if it is greater than 0 then this condition will work
d)by foreach one by one result will go to $row variable and by $data[] one by one row will be inserted into $data array and this function will return this array.

Page 11

Syntax to write queries


1 get is function in which we can pass the following parameters
$query = $this->db->get('mytable');
// Produces: SELECT * FROM mytable
2 To put limit 10, 20  in query as given below
$query = $this->db->get('mytable', 10, 20);

3 We can pass by using where condition by using below query
$query = $this->db->get_where('mytable', array('id' => $id), $limit, $offset);


Page 12
Syntax to write queries

4 Field name can be passed of a table as given in below query
$this->db->select('title, content, date');
$query = $this->db->get('mytable');


5 Subqueries can be passed as given below

$this->db->select('(SELECT SUM(payments.amount) FROM payments WHERE payments.invoice_id=4') AS amount_paid', FALSE); 
$query = $this->db->get('mytable');

There are many examples you can see in codeigniter website
We can pass like this also
$query=$this->db->query(‘select name from my_table’);
Result() function returns the array of objects


Page 13
Calling model function

Now write code in controllers/site.php
Now write the code given below in site.php 

<?php
class site extends  CI_Controller
{
    
    function index()
    {
        $this->load->model('mymodel');
  
	$data['records']=$this->mymodel->getallmodel();
        
        $this->load->view('home',$data);
    }
    function about()
    {
        $this->load->view('about');
 
    }    
}
 
?>

Comments:
a)By ist line the model will be load in this file
b)Now store all the data in data array and pass it to view home


Page 14
Print records in view


Now open views/home.php and paste the code

Now write the code given below in site.php

<p>
    
    <?php print_r($records); ?>
    
</p>

Comments:
$records is the array of records which is passed from the controller and printed in the front end.

Page 15
Print records row wise


<p>
    <?php foreach($records as $row): ?>
   <h1> <?php echo $row->firstname; ?>
   </h1>
   <?php endforeach; ?>
    
    </p>

Comments:
a)Now by foreach we can display one by one record also by using h1(heading tag)


Page 16
Using query syntax in model file

Make a table data in the database with id,title,author and contents enter the data in the database
Models->data_model.php make a new file in models folder and write the code given below.


<?php
 
class data_model extends CI_Model
{
    function getall()
    {
        $q=$this->db->query("select * from data");
        if($q->num_rows()>0)
        {
            foreach ($q->result() as $row)
            {
                $data[]=$row;   
	    }
            return $data;
        }
    }
    
}
?>

Comments:
$q=$this->db->query("select * from data");
It is used to run a select query in the database 

Page 17
Calling model function

Now open controllers->site.php and write the code given below

<?php

 
class site extends CI_Controller {
	public function index()
	{
            $this->load->model('data_model');
            $data['rows']=$this->data_model->getall();
		$this->load->view('home',$data);
	}
         
}
?>

Comments:
a)By ist line we will load the model file and we will store the array in the $data[‘rows’] variable by accessing the data from database.
b)$this->load->view('home',$data);
by this we will load the view and send the records in the view.


Page 18
Print records row wise


Open views->home.php and write the code given below 

<?php
 
foreach ($rows as $r)
{
    echo '<h1>'.$r->title.'</h1>';
    
    
}
 
?>

Comments:
a)By using the above code we will fetch the records one by one in $r variable and we will show these rows by using this code.

Page 19
Print records row wise

Now check in browser after writing code as given below.

<?php
 
foreach ($rows as $r)
{
    echo '<h1>'.$r->title.'</h1><br/>';
    
    echo $r->content;
    
}
 
?>

Comments:
a)Now you can display the other fields of table also like content field of table
Now open data_model.php and write the text given below




done




