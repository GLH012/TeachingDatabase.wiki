# What is PuTTY

PuTTY is a free implementation of SSH (and telnet) for PCs running Microsoft Windows, that runs on Linux released in 1997. The version on university computers has been updated to 2016, with release 0.67 which is not the latest release but gets the Job done. 

## Connecting to PuTTY

While connected to [**USC Anywhere**](https://github.com/GLH012/TeachingDatabase/wiki/USC-Anywhere) through either browser or Citrix Workspace navigate to the Apps tab and open up PuTTY.

![](https://i.imgur.com/Fot2ZlB.png)

Once PuTTY opens a window should appear, you will have been supplied with a Host Name or IP address, we were supplied with a Prod server IP, and a Sand server IP. Sand was not set up properly so we didn't use it. Left the port as 22, and connection type as SSH. You can alter some other things here in the category, and how the configuration closes. 

![PuTTY Config](https://user-images.githubusercontent.com/48269761/163743248-6b30f8aa-c813-4b1d-b504-6121aab730fa.png)

After opening it up it brings you to a Linux CLI Terminal where it prompts you to login. The username and password should be your login details to USC if given the authority to access the database.

![CLI Terminal censored](https://user-images.githubusercontent.com/48269761/163743416-28a7f92f-fe8d-478b-ab20-bd5a87f2d4f3.png)

# Basic Commands

If you are unfamiliar with Linux and unix commands this [Link](https://maker.pro/linux/tutorial/basic-linux-commands-for-beginners). Has a ton of useful information on each Command and what they do.

# Pulling Git to PuTTY

Since we are using GitHub to keep the code in one space, we are able to pull code from git like with did with our own computers. 

Using the line below we can throw this into our projects Directory. Followed by example.

> git clone https://github.com/GLH012/TeachingDatabase.git 

![Cloning Git](https://user-images.githubusercontent.com/48269761/165233521-e05deb76-453b-42e6-acd2-2a16741ddb1d.png)

Then pulling from the Git is simply the line below, followed by example.

> git pull https://github.com/GLH012/TeachingDatabase

![pulling from git](https://user-images.githubusercontent.com/48269761/165233644-e9378a2f-f39d-4974-bacd-bbf2d95019ad.png)

## Running Python off PuTTY

So the main thing with this project is to make the SSH connect to a browser, and to the MySQL database, we were provided with some code to make that happen and here's what we did.

Sudo python3 teachingDbMain.py - and that produced the following. Which is like a program within PuTTY, you could run bottle specific commands in this section and it would show user connections.

![sudo py3 tdbmainpy](https://user-images.githubusercontent.com/48269761/163743019-e3c9ec3b-bbe5-4492-84ae-13439e185622.png)

Leaving this open in the terminal, opening Chrome put the IP into the address bar, it would eventually load the following.

![Website](https://user-images.githubusercontent.com/48269761/163896314-590f8f09-e290-48c9-93d1-831d19c33980.png)

User connections to the server (in Terminal)

![connections to the server](https://user-images.githubusercontent.com/48269761/163896609-d5fe90d3-b1a2-4ba6-9110-9785c98d52cb.png)



