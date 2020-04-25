# Hints
![](https://github.com/Shashied/Bugbounty/blob/master/Images/3/1.PNG)

# Flag 0

In MySQL, # represents the start of a comment. This means the rest of the line will not be parsed as SQL. This is a common technique in SQL injection to force the trailing SQL after the injected SQL to be ignored.

In this case, by putting ' UNION SELECT '123' AS password# in the username field, it makes the command that's executed:

SELECT password FROM admins WHERE username='' UNION SELECT '123' AS password
This returns a row with '123' as the password column (regardless of the username provided), allowing you to log in with any username and the password '123
![](https://github.com/Shashied/Bugbounty/blob/master/Images/3/2.PNG)
![](https://github.com/Shashied/Bugbounty/blob/master/Images/3/3.PNG)

#Flag 1

#Flag 2
![](https://github.com/Shashied/Bugbounty/blob/master/Images/3/4.PNG)