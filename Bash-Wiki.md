# Useful Guide for Bash Scripting

**Creating bash file:**

`touch bashfile.sh`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-1.png)

To execute bash file run it like this:

`./bashfile.sh`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-2.png)

> Note: Since ".sh" files are sensitive that's why their permission is off by default.

To give it permission write:

`chmod +x bashfile.sh`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-3.png)

edit your "bashfile.sh" and write:
echo "Hello World"
then execute it...
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-4.png)
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-5.png)

Linux Terminal Commands run on bash,Try writing "ls" in bashfile.sh and execute it:
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-6.png)
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-7.png)

**If you want to rewrite last command type**
`!!`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-8.png)

**Comment's in Bash**
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-9.png)

**To check current directory type**
`pwd`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-10.png)

**Reading file**

First create a text file
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-11.png)
Then write something in it
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-12.png)

Now to read the file you can use:

`cat textfile.txt`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-13.png)

To display few lines (Such as first two) you can use:
`head -n 2 textfile.txt`
> where -n is the number of line from the top
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-14.png)

Same as that if you want to view last 2 lines you can use:
`tail -n 2 textfile.txt`
> where -n is number of line (from the last)
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-15.png)






