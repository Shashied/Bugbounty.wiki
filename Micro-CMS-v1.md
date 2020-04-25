# Hints

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/1.PNG)

***

***

# Flag 0


As the hints says it is the page indexes that need to be observed. Here the _testing page_ is no. 1 while _markdown test_ page is 2. So if a new page is created it should be page 3. However it displayes page number 13. Which mean there should be something in between page 2 and 13.

***

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/2.PNG)

When accessing the pages one by one it shows a forbidden page

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/3.PNG)

When the forbidden page is edited it will give the _flag 0_

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/4.PNG)


***

***

***
# Flag 1

Inputs can be entered through page 2.
Here it looks like a possible SQL injection ' is used to limit strings in SQL. 
This is a common techniques to find SQL vulnerabilities.

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/5.PNG)
***
***
***
# Flag2

A javascript alert can be entered to the input filed. Clicking back on home will reveal the flag in the alert box

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/6.PNG)
***
![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/7.PNG)

***
***
***
# Flag3
A payload can be inserted through the input fields to get the flag. Creating the page with a payload will give up the flag

![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/8.PNG)
![](https://github.com/Shashied/Bugbounty/blob/master/Images/2/9.PNG)
