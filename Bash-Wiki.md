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

**To declare variable in bash use**
`myvar=hello`
> Remember no gaps between it
and to call variable type dollar sign before variable and echo it:
`echo $myvar`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-16.png)

**Aliases**

alias is a shortcut to reference a command. It can be used to avoid typing long commands
So instead of writing this:
`ls -l -a -h -t`
You can write this:
`alias lsss="ls -l -a -h -t"`
and use it like this:
`lsss`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-17.png)
To remove alias you can use this:
unalias lsss
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-18.png)
> To check all alias use command "printenv"

**Change Prompt**

You can change prompt setting by using:

`export PS1="\ncommand here> " `
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-19.png)

You can also use color in prompt:

`export PS1="\e[1;31m\nCODE: \e[39m"`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-20.png)

Setting won't be same forever it will change to default as you close the terminal
to make them permanent change ".bashrc"
> Note: Don't edit anything unless you know what you are doing

![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-21.png)

I have edit my .bashrc and add the path of my art:
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-22.png)

Now whenever i open  my terminal it will show the art:
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-23.png)

**Download file you can use command line:**

`wget \`
`http://releases.ubuntu.com/18.10/ubuntu-18.10-desktop-amd64.iso`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-24.png)

You call also use curl for this:

`curl \`
`http://releases.ubuntu.com/18.10/ubuntu-18.10-desktop-amd64.iso \`
`--output ubuntu.iso`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-25.png)

> Did you notice you can give multi line command by using \ at the end
> You should try:
> ![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-26.png)

**Unzip tar file:**

`tar -xf ziped-file.tar`
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-27.png)

**Redirection:**

Consider there is a long file you want to read by scrolling by using pipe "|" you can do this:

`cat textfile.txt | more`

![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-28.png)
![](https://github.com/syedumerqadri/Bash-Cheat-Sheet/blob/master/Images/pic-29.png)
>Note: Press Enter to scroll...



