Page 1

Python Installation


Download the python by using the url as given below

https://www.python.org/ftp/python/3.4.1/python-3.4.1.msi

Or download the python 3.4.x from google

Now install it.After installation you can check python in the following path

Start->All Programs->Python

If it exists it means python is installed on your system



Page 2

Print


Now open command line and go to python path in command line like as given below
cd python34  (It may be changed depends on python version You can check this in c drive after installation of python)
cd python


Now write the code given below and press enter

print('hello')

Page 3
Execute python file

Now create a folder test  in python34 folder and keep a python file with name test.py in test folder and
write the code given below in the file

def main():
    print ('hello, world') 
if __name__ == '__main__':
    main()
    
    
Now open command line and you can run this file by  following the given steps

cd python34
python test/test.py

Now output will be displayed


Comment:
1) if statement will check if module name is main then it will call main function
2)def main is declaration of function main you can use any other function name also.
we will use it in next steps.

Page 4

write the code given below in the file test.py and save it

def myfriendname():
    print('himank')
    print('nehal')
    print('mayank')

myfriendname()

Now open command line and you can run this file by  following the given steps

cd python34
python test/test.py

Now you will see output.

comment:
1)In this myfriendname is function name
2)We are calling myfriendname ()

Page 5

For loop

write the code given below in the file test.py and save it

def myforloop():
    myfriends=['himank','nehal','mayank']

    for fname in myfriends:
        print (fname)

myforloop()

python test/test.py

Now you will see output.

comment:
1)In this myforloop is function name
2)myfriends is list
3)for is loop it will take one by one item from myfriends list and print it out
4)myforloop() is calling of function

Page 6

Function with in function

write the code given below in the file test.py and save it

def myforloop():
    myfriends=['himank','nehal','mayank']

    for fname in myfriends:
        print (fname)



def checkloop():
    myforloop()

checkloop()
python test/test.py

Now you will see output.


Comments:
1)myforloop is function
2)checkloop is function and calling myforloop function
3)checkloop is calling of function to execute the code in this function.

Page 7

Argument

write the code given below in the file test.py and save it

def checkargument(myarg1):
    print(myarg1 * myarg1)

def getsquare(sqvar):
    checkargument(sqvar)

getsquare(4)

python test/test.py

Now you will see output.



comments:
1) checkargument is function name
2) myarg1 is the argument name
3) getsquare is function name and we are passing 4 as argument

Comment in python

# is used for comment a line in python




Page 8

Read a file

write the names as given below in the file url.txt and save it

himank
nehal
mittali


write the code given below in the file test.py and save it

def print_names(namelist):
    for fname in namelist:
        print (fname)
  
def readfile():
    with open('test/url.txt') as f:
        namelist =f.readlines()
        
        print_names(namelist)
        
readfile()

Comments:
1) with open is the syntax to read the lines of file 
2) f.readlines will read a line and it will put in namelist variable
3)By using print we will print the lines


Page 9
Update list and strip

a=['hi','hello','yes','yahoo']
print(a)
a.append('this is another list')
print(a)

Comments:
1) In this a is list
2) a.append will add a value in list having name a

Strip
This is used to remove leading and end spaces

a=' hi '
print(a)
a.strip()
print(a.strip())

Upper :This will change text into upper case
a=' hi '
print(a)
print(a.upper())

Page 10
count 

write the code given below

str = "this is test for string!!!"
check = "i"
print ("str.count(check, 4, 40) : ", str.count(check, 4, 40))
check = "test"
print ("str.count(check) : ", str.count(check))

comments:
1)count function will check the number of i and test exists in statement

find

str = "this is test now body"
check = "test"
print (str.find(check))

Comments:This tells the position of string in a statement

Page 11

join

joinvar = "#";
listvar = ("hd","dy","mn"); 
print (joinvar.join( listvar ));

comments:
1) Joinvar is variable and it will attach with each element of list listvar and it will results into string

len

str = "#3434343";
print (len(str));

comments:
1)It will return the length of characters


swapcase

str = "abcdddfE";
print (str.swapcase());

comments:
1)It will change the case of characters



Download python 2.7 because many of software works with it url is given below

https://www.python.org/download

download virtual environment
https://pypi.python.org/pypi/virtualenv
install in a seperate folder

d:/nishant/project/virtualenv-1.11 >python virtualenv.py d:/flasktest

after that 
d:/flasktest/Scripts pip install flask

d:/flasktest/Scripts activate

Run your python script
python app/project1/project1.py


 env/bin/pip install MySQL-python

C:\Windows\System32\drivers\etc\
open hosts file
write like 
#Virtual Hosts 
172.25.65.47    mediawiki.annalect.local


done.....
