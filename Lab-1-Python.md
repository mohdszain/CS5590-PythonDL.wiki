**Author:** Shajee Uddin Zain Mohammed

**Objective:** To learn the basic concepts of the python language.

**Features:** 
To validate a password; 
To find a middle word of a sentence, longest word of a sentence, reverse of a sentence; 
To find a triplets whose sum is zero; to find the common and uncommon from two lists.

**Configuration:** 
Python 3.6.4, PyCharm version 2017.3.3

**Input/Output**
1) Validation of password:

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/validate.jpg)

2) Program for

a. Middle word

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/middleword.jpg)

b. Longest word

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/longestword.jpg)

c. Reverse of a word

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/Reverse.jpg)

3) Triplets sum equal to zero

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/triplets.jpg)

4) Students enrollment

![](https://github.com/mohdszain/CS5590-PythonDL/blob/10521be5b74530a0a75665a973cf14d67304360b/Lab%201/Documentation/studentslist.jpg)

**Implementation**:
1)Validation of password

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/validatecode.jpg)

Here I have used the "re" library which helps for the regular expression, searching a pattern and strings. 
The 'if, elif and else' holds the conditions that are required to get the desired output.

2)
a) Middle word

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/middlewordcode.jpg)

I have used the concept of median here. As we find the median for odd number of position as the middle postion and for even number of position, we take the middle two numbers. In my code used the same concept. As the array starts from [0]th position, I have taken the position for even as (n/2)-1 and n/2.

b) Longest word in the sentence

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/longestwordcode.jpg)

After giving an input as sentence, I splitted the sentence into list and sorted according to the length of the word, and returned the last word of the list i.e., the longest word.

c) Reverse of a sentence

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/Reversecode.jpg)

As we all know that we use[::-1] to reverse the given string as 'Hello world' to 'dlrow olleH', but we required to find the reverse postion of each letter in the word. For instance 'Hello world' as 'olleH dlrow'. So I used the "reversed()" function(it is used the just reverse the position of the word without changing the position of the letters in the word) with [::-1] to get the desired output.

3) Triplets sum equal to zero

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/tripletscode.jpg)

In this program, I first sorted the array and started to add the first two number with the last one, if the result of the sum was less than the first number then I incremented the postion of the first numbers and vice versa. The position of the numbers are incremented till all numbers has been covered.

4) Students list

![](https://github.com/mohdszain/CS5590-PythonDL/blob/master/Lab%201/Documentation/core%20code/studentslistcode.jpg)

Here I used to "AND(&)" operator to find the common students enrolled in both the classes and "OR(^)" operator to find the students who are enrolled in only one class.

**Deployment**
1) Clone the file on your computer.
2) Download Python 3.6.4 and PyCharm IDE on your PC.
3) Open PyCharm, click on file->open->files location of the clone file.
4) Select a file you want to execute.
5) Right click on mouse then select run "filename".
6) Enter the input and check the results.

**Limitation**
1) In validation of password, the password must contain at least one upper case, lower case, a number, one special characters such as [$@!*]. Spaces are not accepted.
2) In finding middle word its recommended to use only one statement, paragraphs are not recommended.
3) While entering inputs for the triplets make sure you should the numbers by spaces instead of using commas','.

**References**
www.geeksforgeeks.org;
www.stackoverflow.com;
www.w3schools.com.