# What is Putty

Putty is a free implementation of SSH (and telnet) for PCs running Microsoft Windows, that runs on Linux released in 1997. The version on university computers has been updated to 2016, with release 0.67 which is not the latest release but gets the Job done. 

## How to use?

You will have been supplied with a Host Name or IP address, we were supplied with a Prod, and a Sand. Sand was not set up properly so we didn't use it. Left the port as 22, and connection type as SSH. You can alter some other things here in the category, and how the configuration closes. 

![PuTTY Config](https://user-images.githubusercontent.com/48269761/163743248-6b30f8aa-c813-4b1d-b504-6121aab730fa.png)

After opening it up it brings you to a Linux CLI Terminal where it prompts you to login. 

![CLI Terminal censored](https://user-images.githubusercontent.com/48269761/163743416-28a7f92f-fe8d-478b-ab20-bd5a87f2d4f3.png)

## Basic Commands

If you are unfamiliar with Linux and unix commands here are some you will use frequently and what they do

* pwd - States absolute path of where you are from root.

![pwd](https://user-images.githubusercontent.com/48269761/163740407-315e22ea-8037-46f0-9bb7-cbcd157162f1.png)

* ls - Lists current files & directories in the current directory.

![ls](https://user-images.githubusercontent.com/48269761/163740548-49a5929f-657d-4ae9-a4f6-43c922ddd26c.png)

* cd - Used to Navigate to another directory. Cd [directory name] will bring you into the directory you want to go to. cd .. will bring you out of the one you up one dir, and cd on it's own will return you to the home directory of the current environment. 

![cd project](https://user-images.githubusercontent.com/48269761/163741223-05abca34-6834-498c-bf1d-c5204ea01121.png)

![cd dot dot](https://user-images.githubusercontent.com/48269761/163741237-639ae117-1314-421c-beea-8fcb7a8afee3.png)

![cd](https://user-images.githubusercontent.com/48269761/163741250-d2ba284b-1913-4392-b41a-66774e52267d.png)

* mkdir - to make directories, Spaces between words will make separate directories. so in current example

![mkdir](https://user-images.githubusercontent.com/48269761/163740609-203852db-a4e0-400c-a38c-7c35b76a598e.png)

* rmdir - to remove directories 

* man - gives you a list of commands for the command you are looking into 

* --help - similar to Man except more specific

* sudo - 

* apt - 

## Running Python off Putty

So the main thing with this project is to make the SSH connect to a browser, and to the MySQL database,
We were provided with some code to make that happen and here's what we did.

Sudo python3 teachingDbMain.py - and that produced this

![sudo py3 tdbmainpy](https://user-images.githubusercontent.com/48269761/163743019-e3c9ec3b-bbe5-4492-84ae-13439e185622.png)

