Page 1

Document.write use

Make a file javascript.html and put the code given below in the file


<html>
    <head>
 <script type="text/javascript">
document.write("<h1> javascript basic</h1>");
document.write("<p> hello truelearner.com</p>");
</script>  
    </head>
    <body>
    this is the body part
</body>
</html>


Comments:

<script type="text/javascript">

a)This is the syntax of javascript we have to declare the type of script we are using in it.
b)Javascript is written in two tags

<script type="text/javascript"></script>

only then that script will be considered as javascript
c)Javascript is free and generally used for client side validation or in browser side
d) This can be used to dynamically change html like color you want to change
e)document.write("<h1> javascript basic</h1>");
the html page is like a document for the javascript
f) This is used for writing the text on a document we write the text in the double quote and html can be written in javascript by using this.


Page 2
variable usage

<html>
        <head>
 <script type="text/javascript">
var mytext='this is a variable';
document.write(mytext);
 </script>  
    </head>
    
<body>
   
</body>
</html>

Comments:
a) var mytext='this is a variable';
b)We assign the variable of javascript by using var keyword
c)We can write this variable by using document.write and we do not need to put the javascript variable in double quotes.


Page 3

alert usage

Keep code given below in .html file and check it at browser


<html lang="en">
<head>
         <script type="text/javascript">
function my_func()
{  
    var temp=document.frm1.istno.value;
        if(temp=='')
    {
        alert("enter a name");
        return false;      
    }
    else
    {        return true;
    }
}</script>  
</head>
<body>
<form action="index4.html" method="post" name="frm1" onsubmit="return my_func()" >
   name<input name="istno" type="text"/><br/>
    <input name="sub" type="submit" value="insert"/><br/>
   </form>
</body>
</html>


Comments:
a)function myfunct() here we are defining a function in javascript and this function will run when we call it
b)Istly write a form code and put action=”index4.html” make a file index4.html and write in that form is submitted.
c)There is an attribute of form called onsubmit write the function name which should be called onsubmit if the function returns true then action of form will work otherwise it will not work
d)Take a textbox and a submit button now write or define function in javascript name it function myfunc()
e)Now in function temp is the variable of javascript

var temp=document.frm1.istno.value;

By this code we can get the value of the textbox with name istno here form name is frm1 and textbox name is istno
g)Now if the value is blank then if else statement will run
if temp==’’ then it will show a message enter a name

alert(‘enter a name’);

It is the function in javascript it is used to show the message and by using return false false value will be passed
i)Now if the textbox is blank and when you click on submit button then error message will appear and action will not work

Page 4

Page display

<html lang="en">
<head>
    <title><!-- Insert your title here --></title>
</head>
<body>
    form submitted
    <!-- Insert your content here -->
    
    
</body>
</html>


Comments:
a) This form is to show the html page which will be shown after redirection.


Page 5

Function call

<html lang="en"><head> 
       <script type="text/javascript">
function my_func()
{   
var temp=document.frm1.istno.value;   
    if(temp=='')
    {        alert("enter a name");
        return false;     
    }    else    {     window.location="index4.html";    }
}</script>  
</head>
<body> 
<form action="index4.html" method="post" name="frm1" >
   name<input name="istno" type="text"/><br/>
   <input name="sub" type="button" value="hi hello" onclick="my_func()"/><br/>
</form>
</body>
</html>



Comments:
a)window.location="index4.html"; in this if the textbox is not blank then the page will be redirected to the page defined in window.location here is redirection of page is by using javascript without using submit button.
b)window.location is the javascript syntax to redirect a page.

<input name="sub" type="button" value="hi hello" onclick="my_func()"/>

C)In this we have taken the type is simple button and it can not submit the form and we are calling the function myfunc onclick of this button this function will work when we will click on this button.

Page 6
Onmouseover event

<html lang="en">
<head>
         <script type="text/javascript">
 
function my_func()
{
  alert("this is showing on onmouseover");
  
}
 
</script>  
</head>
<body>
   
<form action="index4.html" method="post" name="frm1" >
   name<input name="istno" type="text"/><br/>
     <input name="sub" type="button" value="on mouse over effect" onmouseover="my_func()"/><br/>
</form>
</body>
</html>


Comments:
a)onmouseover here we are calling the function on mouse over of a button when you will move the mouse on the button then this function will be called
b)in my_func() function we are showing a message.



Page 7
Onclick event

<html lang="en">
<head>
         <script type="text/javascript">
 function my_func()
{
 var answer= confirm("are you sure you want to move on next page");
 if(answer==true)
 {   
    window.location="index4.html";
 }
 else
 {  
    return false;
 }
} 
</script>  
</head>
<body>
   <form action="index4.html" method="post" name="frm1" >
   name<input name="istno" type="text"/><br/>
     <input name="sub" type="button" value="use of confirm button" onclick="my_func()"/><br/>
</form>
</body>
</html>


Comments:
a) var answer= confirm("are you sure you want to move on next page");
In this we are using confirm function of javascript
b)when we click on a button a window will appear with the message defined in it there will be two buttons yes or no when you will click on yes then it will return false we are storing the ans in the javascript variable if you will click on yes it will be redirected to the page index4.html


Jquery basic

Post data

How to post the data using jquery
write the code given below to post the data using jquery

<?php

if($_REQUEST['istname1']!='')
{
    $myFile = "testFile.txt";
    $fh = fopen($myFile, 'w') or die("can't open file");
    $stringData = $_REQUEST['istname1'];
    fwrite($fh, $stringData);
    $stringData = $_REQUEST['secondname1'];
    fwrite($fh, $stringData);
    $stringData = $_REQUEST['thirdname1'];
    fwrite($fh, $stringData);
    fclose($fh);
}
?>
<html>
    <head> 
 <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.4.2/jquery.min.js">
</script>
         <script type="text/javascript">
            $(document).ready(function(){
                $('#save').click(function(){
                   istname=document.getElementById("firstname").value;
                    secondname=document.getElementById("secondname").value;
                    thirdname=document.getElementById("thirdname").value;
                       $.ajax({
                    url:window.location,
                    type:'POST',
                    data:{
                        istname1:istname,
                        secondname1:secondname,
                        thirdname1:thirdname,
                       },
	           });
                });
              });
           </script></head>
    <body>
        <div id="myname">dfdsswfsd</div>
        <input type="text" name="firstname" id="firstname"  />
        <input type="text" name="secondname" id="secondname"  />
        <input type="text" name="thirdname" id="thirdname"  />
        <input type="button" name="save" id="save" value="save" /> 
        
        
        
    </body>
</html>


comments:
a)We will include the jquery file in it to use the jquery.

    <script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.4.2/jquery.min.js">        </script>


b)Now create text fields and submit button.Textfields are istname,secondname,thirdname .

$('#save').click(function()



save is id of submit button and on click of that buttton this function will run .In this function we are getting the values of istname,secondname,thirdname.
d)$.ajax is syntax to use ajax .In this we will pass type like get or post and url (the page url )where the action will be done In this we have taken current page url and then pass the values in data array like istname, secondname,thirdname.
Now write the code given below before the html code .
When we will click on the save button then this code will run and this will create a text file and insert the data in that text file .
You can store the data in database also .


By this way you can post the data by using jquery .Now check it in browser and click on save button and check the text file created in the same folder of files.


Page next
Multiple check box selection

Sometime there are multiple checkboxes on a page and you want to select all the checkbox onclick of a button .write the code given below in test.html file.

<html><head></head><body>

 <span><a href="javascript: void(0)" onclick="checknew()" style="color:#ffffff"> Click all 

that Apply</a></span> 

 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="1" />cat1<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="2" />cat2<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="3" />cat3<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="4" />cat4<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="5" />cat5<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="6" />cat6<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="7" />cat7<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="8" />cat8<br/>
</body></html>


comments:
1)In href link we put javascript :void(0) It disable the functionality of href link so that we can call the function of javascript onclick of this hyperlink .
2)Name of checkboxes is an array chk[] it is useful when we have to reterieve the value of selected checkboxes .when we submit a form.
Write the code given below in test.html file

<html><head>
<script type="text/javascript">
function checknew()
{
	 
	 var array = document.getElementsByTagName("input");
	 
	 
	 for(var ii = 0; ii < array.length; ii++)
	 {
	 
	    if(array[ii].type == "checkbox")
	    {
	       if(array[ii].className =='chkclass')
		{
		 array[ii].checked = true;
	 
		}
	 
	 
	    }
	 }

}
</script>
</head><body>


<a href="javascript: void(0)" onclick="checknew()" style="color:#000000"> Click all that 

Apply</a><br/>

 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="1" />cat1<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="2" />cat2<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="3" />cat3<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="4" />cat4<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="5" />cat5<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="6" />cat6<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="7" />cat7<br/>
 <input type="checkbox" name="chk[]" id="chk[]" class="chkclass" value="8" />cat8<br/>
</body></html>

Comments:
1)checknew is a javascript function it will checked all the checkboxes on click of click all that apply .
2)document.getElementsByTagName("input");It will get all input elements of html into array and it will select all the checkboxes which are existing in the document.

page next
split function

<script type="text/javascript">

var hid1 =document.getElementById("hid1").value;

var n=hid1.split("'");
var arrlen=n.length;
var songlist='';
for(var k=0;k<arrlen;)
{
	alert(n[k]);
}
</script>


<input type="hidden" value="this'isbett'erid'eatodown'load" name="hid1" id="hid1" />




comments:
1)Put a value in hidden variable with single quotes and now in javascript get hidden field
2)hid1.split("'"); this will split the string into the array with pattern '
3)By using var arrlen=n.length; you will get the length of the array
4) By using forloop we will get the value of each element

done

