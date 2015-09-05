# Introduction

Greetings young Padawan! So you've decided to venture forth and join our ranks in building something useful and maybe earn some programming-wisdom along the way. We are grateful. There is much to learn. And this guide will help you get on the right tracks, right from the very start.

This guide is aimed towards beginners who haven't contributed to open-source projects before, or haven't worked with a team of developers. However, it is expected that you are familiar with Python, Django and Git. This tutorial will help you with the project setup and will give instructions to run the test suite.

### Getting Involved

You are welcome to [join our Slack group](https://djenesis.herokuapp.com). This is where we discuss the project and make decisions. We love having new people and their ideas and contributions. The Slack is also a good place to ask questions and get help. 

*Note: This guide was written to work with an Ubuntu installation and uses the corresponding commands for demonstrations. Commands for Windows and Mac and possibly changes in commands for alternate Linux distributions will be included soon.*
# All Jedis Fork & Clone

The very first step to becoming a  Contributr Jedi is to, of course, have a copy of the project to hack and improve (or maybe create an evil twin). Creating a fork is exactly that, creating a twin, an identical copy. 
[This](https://github.com/Djenesis/contributr) is where the Contributr project lives. This is the main copy of the project. This copy of the project is the one which will be eventually deployed on to a server and used by the users. You will *never* make a direct change to this copy, even if it comes to pass that you are given write-access to the main repository. We will go into details on contributing at a later stage. For now, go to the main repo and click on the 'fork' button on the top right-hand side of the page. A copy of the project, in its current stage is made on your profile, which now lives at, say github.com/padawan/contributr (for a user called 'padawan'). Making changes to this copy will *not* directly affect the main copy. Well that's the whole point, giving you a copy to play with and be creative! And maybe break a few things.

"Well, now I have a copy of the project in my GitHub profile, how do I work on it?" Good question! To start working on the project, you need a copy of the thing in your computer. This is called creating a 'clone'. To clone the repo, choose a folder of your liking on your hard disk, where you want to keep this project, and run these commands:  

```bash
$ cd into/your/folder
$ git clone https://github.com/padawan/contributr.git
```

Now you have a copy of the project, ready to be worked upon. But you need to gear up before you can begin any actual combat training. And therefore we have the tactfully named next section...

# Gearing Up

Before you can write or edit any code, or attempt to run the development server, or the test suite, you need to get some work done. You can, of course use any text-editor of choice (although if you're not using vim, I will probably count you for a weakling and an inferior life-form). This section will help you set up your environment for development and testing. 

Let's start at the very beginning.

## Installing pip 

pip is an extremely useful package manager utility we will be using to install, remove or upgrade our packages. It's super simple to install:

On Debian and Ubuntu:
```bash
$ sudo apt-get install python-pip
```
On Fedora:
```bash
$ sudo dnf install python-pip
```

*Note: You can use `python3-pip` to install the Python3 specific version of pip.*

Good. Now that we got that out of our way, we can get in to installing all sorts of packages. We'll begin with the most important one, our virtual environment.

## vitualenv and virtualenvwrapper

A virtual environment lets you create multiple development setups on your system with potentially different versions of packages or packages and tools specific to a single environment without affecting the system-wide packages. The tool which helps us do this is called `vitualenv`. `virtualenvwrapper` is an extension of `virtualenv` that lets us manage different virtual environments. Let's go ahead and install both of them:

```bash
$ sudo pip install virtualenv
$ sudo pip install virtualenvwrapper
```

Nice work! Now we're getting somewhere! Onwards to setting up our virtual environment and other seemingly frustrating and unexciting project setup!

## Creating your virtual environment

To create our virtual environment, we need to point it to our python installation. A quick way to investigate its installation directory is to run: 

```bash
$ which python3
```

It will return the path to the python3 installation (you may be using Python 2.7, I'm not judging). For me, it returned `/usr/bin/python3`. It may be different for you. In any case, now that we solved that mystery, let's create our virtual environment:

```bash
$ mkvirtualenv --python=/usr/bin/python3 contributr-dev
```
Please note that you don't need to run this command in any specific directory, you may stay where you ran the `git clone` command, where your local copy of the project is.

'contributr-dev' is what we will call the new virtual environment. You may give it any name you like, but it's always a good idea to give it a name which makes sense to your project (except if you chose 'batman',then stick with 'batman'). You will notice that your command shell has a prefix `(contributr-dev)` to it. This indicates that this is the active virtualenv. To deactivate the current virtualenv:

```bash
(contributr-dev)$ deactivate
```

And to activate it again:

```bash
workon contributr-dev
```

## Installing the requirements

Right. On to some serious work. We have divided the project requirements into different types of builds: development, testing and production. Your `contributr-dev` environment will double up as a development environment as well as your testing environment. Therefore, we need to install both the corresponding requirements. You will do so by cd'ing into the `requirements` folder, the command for which will look like this if you're still at the location where you ran the `git clone` command:

```bash
(contributr-dev)$ cd contributr/requirements/
```
Now, we will use a text file which holds all the packages needed and their version numbers to install all of them with one command:

```bash
(contributr-dev)$ pip install -r requirements_dev.txt
``` 

Whoa! Space-age-fu! Now, do the same thing with the testing requirements:

```bash
(contributr-dev)$ pip install -r requirements_test.txt
```

Superb! Pretty neat, isn't it? We can see all the packages currently installed in the virtual environment by running:

```bash
(contributr-dev)$ pip freeze
```
Only one more step to go. Let's wrap this up!

## Setting the settings

As I mentioned before, Contributr has different settings for different build environments, and we need to point our virtual environment to the correct one in order to make sure the project has everything it needs to run on our local development server. Enough talk! Run this command to go into your virtual environments configuration folder:

```bash
(contributr-dev)$ cd $VIRTUAL_ENV/bin
```
Make sure the `contributr-dev` virtual environment is active. This folder holds files that lets you do things, namely set environment variables and so on, specifically for the current virtual environment. What you will be doing, precisely, is set-up `SECRET_KEY` and `DJANGO_SETTINGS_MODULE` variables as environment variables for the virtual environment `contributr-dev`. The project settings are set-up to obtain them from the environment. This is done to a) Keep the SECRET_KEY safe by not having it in a text format in the settings module and b) To enable the project to work with different settings according the build environment (dev-testing or production). Let's do this right now! We'll set the variables in a file  called `postactivate` which, not so surprisingly can be used to perform actions once the corresponding virtual environment is activated. Edit the file likewise:

```bash
(contributr-dev)$ vim postactivate
```
Or (no judging):
```bash
(contributr-dev)$ gedit postactivate 
```
Add these two lines to the file which is presented to you:

```python
export SECRET_KEY="your_secret_key"
export DJANGO_SETTINGS_MODULE="contributr.settings.local"
``` 

Save and close this file. Now we will unset these variables using the `postdeactivate` file. Open it by running the commands: 

```bash
(contributr-dev)$ vim postdeactivate
```

or (my oh my):
```bash
(contributr-dev)$ gedit postdeactivate
```

And add these lines:

```python
unset SECRET_KEY
unset DJANGO_SETTINGS_MODULE
```

Congratulations young Padawan, you have successfully completed the training course! A very select few make it all the way without as much as a scratch, but here you stand! However, before you leave the training fields, you must pass a final test. And we need to get you ready for this last, and final stage.

## You are ready
You've now edited the `postactivate` and `predeactivate` files and are now ready to run the local development server to see if everything is set up right, and works. Type `cd` to go to your home folder and `cd` into the clone directory. 

Type `deactivate` to deactivate the virtualenv and run the command `workon contributr-dev` to activate the virtualenv again. This is necessary to set the environment variables we just set. `cd` into the folder that contains the `manage.py` file and run the command:

```bash
(contributr-dev)$ python manage.py migrate
```

Well done! Now the project setup is complete, and your test awaits.

"What is this test?!" you ask. Well, it's a test! (pun intended) Run this command to see if the Force is string in you:

```bash
(contributr-dev)$ python -m pytest
```

The test suite will run and decide if you pass the test (pun intensifies) and eventually join the Holy Order of The Jedi. 

If the Force deemed you worthy, you may proceed to the final stage of your trial. Invoke the mighty server:

```bash
(contributr-dev)$ python manage.py runserver
```

*Note: Oh! The Dark Side are influencing the outcome of your trial by making packages disappear! (you might have to run `pip install dj-static` to make the command work. This will be fixed ASAP.) Damn it Dark Side!*

And of course, go to localhost:8000 in your favorite browser (read Firefox), and you will know if you are indeed, truly worthy. 

Thank you for following this guide. We hope it is self-explanatory. If not, feel free to drop by the [Slack group](djenesis.herokuapp.com) for resolving any issues, improving the guide, find help with the project in any way or simply shoot ideas at us. A good further reading would be the [pull request guidelines](https://github.com/Djenesis/contributr/wiki/Pull-Request-Guidelines) once you're ready to roll out code. May the Force be with you.