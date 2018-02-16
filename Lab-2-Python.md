**Author:** Shajee Uddin Zain Mohammed

**Objective:** The use sets and dictionaries in python programming.To learn about the classes and to use in the web applications for management systems.

**Features:** 
To find all the items that are defined in a range.
The use of dictionary inside a list.
To build a management system that are commonly used.
To find the mode from a random vector list.   

**Configuration:** Python 3.6.4, PyCharm 3.3

**Input/Output**

1. Dictionary for UMKC bookstore

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Store.jpg)

2. Contact list and its functions

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/contacs.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/contacs%20out.jpg)

3. Expense Tracker System

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%200.1.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%200.2.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%200.3.jpg)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%20output.jpg)

4. Most frequent item in vector list

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/mode.jpg)


**Implementation:**

1. Dictionary for UMKC bookstore

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Store%20code.JPG)

Here in this program, I have defined two input values for range one as starting point and ending point. And used these points as values to find their keys in the dictionary and print the output in the given range.

2. Contacts list

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/contacts%20code.JPG)

Here in this program, I have used the "compare" function to compare a single attribute for the value of dictionary from a list and return the all the attributes of that dictionary. We can find the contact by name, number and update the contact numbers in the directory.

3. Expense tracker system

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%20code.JPG)
![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/Expense%20code1.JPG)

The basic concept of the expense tracker system is that to take the details of the savings of a person and to track the expenses that are being made and give what the outcome is as "Spent more than tracked or saved amount in a month". Here I have defined 5 classes that are inherited from one another and which calculates all the necessary attributes that are required.

4. Most frequent item in vector list

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%202/Documentation/mode%20code.jpg)  

Here I have used random.randint() to generate the random numbers and then from the random numbers I have used bincount() which count the occurrences of the positive integers elements in an array, argmax() return the maximum occurrences from the bincount().
 
**Deployment**

Clone the file on your computer.
Download Python 3.6.4 and PyCharm IDE on your PC.
Open PyCharm, click on file,open,files location of the cloned file.
Select a file you want to execute.
Right click on mouse then select run "filename".
Enter the input and check the results

**Limitation**

1. In the bookstore program, it does not take value for the range as (20,40). We have define the start and the end point separately.
2. In updating the contact list it will just update the number, since the name and email of the person may not change.
3. If you are in the middle of the execution of the expense tracker and by mistake if you press enter by leaving the entry blank, then you need to run the program again and enter the details from the start.
4. For the most frequent items, if the list contains two numbers of the same frequency then it returns only one item.

**References**
www.stackoverflow.com