# I want to help!
Of course everyone wants to help out, that's why you're here. 

Here's how it goes here: 
1. Contribute to Why Not Earth
2. ?????
3. Profit

*profit can include but not limited to: happiness, ice cream, better resume, unwarranted attention for your great work, etc. You won't know. We don't know. Why don't you contribute and find out? ;) 

Choosing from the backlog can be a good way to work on non-mission critical features that are still needed. Some of these may not always be documented fully... if any issue interests you, but you need more details, please reach out to us on [discord](https://discord.gg/X4tkQf)！

This guide is to help people understand how to use git so they can help us create wonderful things. Don't ask Chris. You'll just get really fucking confused. 

## How To Help
- [Get Started](#get-started)
- [Set Up](#set-up)
  * [What is Git? What is GitHub?](#what-is-git--what-is-github-)
  * [Crash Course in Terminal](#crash-course-in-terminal)
  * [Downloading and Installing Git](#downloading-and-installing-git)
  * [Setting Up Git](#setting-up-git)
- [Contributing](#contributing)
  * [What is a repo?](#what-is-a-repo-)
  * [Cloning A Repo](#cloning-a-repo)
  * [Launch Local Server](#launch-local-server)
  * [Create A Branch](#create-a-branch)
  * [Pull Up-to-Date Changes](#pull-up-to-date-changes)
  * [Make your code changes](#make-your-code-changes)
  * [Commit Changes](#commit-changes)
  * [Test Locally](#test-locally)
  * [Push Changes](#push-changes)
  * [Send Pull Request](#send-pull-request)
  * [Delete the Branch](#delete-the-branch)
  * [Fetch a Branch](#fetch-the-branch)
  * [Done!](#done-)
- [Congrats, you've contributed to Why Not Earth!](#congrats--you-ve-contributed-to-why-not-earth-)
- [EXTRA Vue and Tailwind CSS Resources](#extra)

# Get Started
Here at Why Not Earth we have many projects going on at once. So, we use Github to manage our code and our project progress. Look. Shinta Mani Wild has its own project management board, right [here](https://github.com/orgs/whynotearth/projects/1). 

![image](https://user-images.githubusercontent.com/5694308/66647265-a74fa980-ec52-11e9-956c-353852dc4a05.png)

![image](https://user-images.githubusercontent.com/5694308/66647399-01e90580-ec53-11e9-8cdf-df43d9eb7fb6.png)

All of these little cards are _**issues**_, or tasks that need to be completed. [Here](https://github.com/whynotearth/shinta-mani-wild/issues/179)'s an issue you can take a look at as an example. 

The whole process kinda goes like this: 
1. Our design department (**ME**) writes out new feature or design related issues to add to the to-do list. 
2. Developers and contributors complete tasks from the project board.
3. Our project management team (**ME**) review and approve changes for developers to merge to _**staging**_.
4. Our QA department (**ALSO ME**) finds bugs on our site and add bug issues to the bug list. 
5. Developers and contributors **SQUASH** these pesky little bugs so we have a beautiful site. 

So you've noticed an issue you can help out with in one of our projects. 

![image](https://user-images.githubusercontent.com/5694308/66267493-75f26a80-e85b-11e9-883f-f3c3a8fa012f.png)

Great! We love you. 

To get started, you only need a few simple ingredients: 
* A working computer with command line / terminal / CMD. 
![image](https://user-images.githubusercontent.com/5694308/66992238-aa83e300-f0f3-11e9-8ae1-02b0bed1e314.png)
* A Github account (or else how will we know you did amazing work?!)
![image](https://user-images.githubusercontent.com/5694308/66992327-d737fa80-f0f3-11e9-8281-6787a3c5038b.png)
* A text editor (Sublime, Visual Code Studio, Bracket, Vim, whatever you like) 
![image](https://user-images.githubusercontent.com/5694308/66992405-f898e680-f0f3-11e9-8aa2-3aeb46b2e267.png)


# Set Up 
## What is Git? What is GitHub? 
**_Git_** is a system to version control a project. You install the Git client locally and use the Git commands to pull from a Git repository, which for us, is hosted on _**GitHub**_, which also provides a GUI for reviewing code, tracking bugs, and managing projects. 

To get a GitHub account, go to [here](https://github.com/pricing) and create a free account. 

## Crash Course in Terminal

A **_command line_**, also called _**terminal**_, is basically an interface that allows you to move around and do things on your computer without your mouse.  
![image](https://user-images.githubusercontent.com/5694308/66992238-aa83e300-f0f3-11e9-8ae1-02b0bed1e314.png)

You can open files, you can download things, whatever. Here's the thing. I'm not an expert. I know how to get from one place to another and do git things. I'm sure it does a hell of a lot more. Meh. 

In this guide we use command line as an intermediate between your computer and git.

If you're helping on a project, make sure that you've navigated to your **_local repo_** (should just be a file in your computer), or you won't be able to access your files or start a local server.  

[Mac Terminal Cheat Sheet](https://skillcrush.com/wp-content/uploads/2016/04/1a-TerminalCommandsCheatsheetMac.pdf)  
[Linux Cheat Sheet](https://skillcrush.com/wp-content/uploads/2016/04/1a-TerminalCommandsCheatsheetMac.pdf)  
[Windows/UNIX Cheat Sheet](https://gist.github.com/jonlabelle/e8ba94cd29b8f63fd7dd3c4f95c1d210)  

## Downloading and Installing Git
To use _**Git**_, you have to download it on your computer first. [Download Git here. ](https://git-scm.com/downloads)
Just follow the instructions to install it on your computer. 

If you are using a Macbook, your terminal might already have Git installed. 

## Setting Up Git
Check that your git is successfully installed by running this in _**command line**_: 
```
git --version
```
If git is fully installed, it will show you which version it is: 
```
git version 2.9.2
```

Next, configure your username and email for git. Use the email you used for your GitHub account. 
```
git config --global user.name "bamboochow"
git config --global user.email "notreallymyemail@gmail.com"
```

# Contributing
Before you start making changes, assign yourself to the issue you're looking at so everyone knows you're in charge of this issue. Issues with no one assigned in the to-do are open for you to contribute to. 

![image](https://user-images.githubusercontent.com/5694308/67257343-bc7bd200-f4b5-11e9-84c5-59473b3fb77c.png)

Now, you can get your own repo of this project and get started!

## What is a repo? 
A **_repository/repo_** is basically a folder that has _**EVERYTHING**_ related to a single project. Shinta Mani Wild has its own. Why Not Earth Website has its own. Bensley.com has its own. A **_repo_** contains the documentation, the code, and the revision history of these projects. 

There are 3 repo versions that you'll need to know about. 
* **Why Not Earth repo**: This is the project folder you want your changes to end up in. It's an example of a _remote_ repo because it's stored in a server that your Git client connects to. 
* **Your own fork of the Why Not Earth repo**: This is your own copy of all thes files in the repo so you can work without messing up other people's code. This is also a remote repo. 
* **Your local repo**: This is a copy of your fork that downloads all the file so it's stored in your own computer. With a local repo, you can make changes and play around with the code. 

So the flow for these repos work like this: 
1. Make changes on your _local repo_ in your computer
2. Push changes to your _fork_ on Github for review.
3. A lead developer will approve your changes and merge them from your fork to the main _Why Not Earth repo_. 

## Cloning A Repo

To work on a project, you need your own copy of this folder first. Your own ****_repo_****, if you're fancy.

Navigate to the project repo you want. This one is Shinta Mani Wild. Its normal link is: 
```
https://github.com/whynotearth/shinta-mani-wild
```

![image](https://user-images.githubusercontent.com/5694308/66637466-479ad380-ec3d-11e9-9c50-e9a531c3f87c.png)

On the upper right hand corner there's a "**Fork**" button. Click that, and you'll have a copy ready for you in the form of a url. If I did it myself, it would be:
```
https://github.com/bamboochow/shinta-mani-wild.git
```

You have to clone it to create a local copy. Open up _**terminal/command line/cmd**_, whatever you call it, and grab the link with your user name in it. Run this command: 

```
git clone https://github.com/bamboochow/shinta-mani-wild.git
```

This will give you a local copy of the code. Git knows this fork as **_origin_**.

Wow. Your very own copy. You did it. 

## Launch Local Server

Next up, if you're not already in the folder, navigate in _**terminal/command line**_ to your local repo. Depending on where you put it, it should be somewhere in your local user files.  

![image](https://user-images.githubusercontent.com/5694308/67547754-77db7b00-f6ef-11e9-8779-b13828ba861c.png)

Each of our projects include some dependencies that you have to download in order for you to help with the project. Some of them are different, depending on which project we're working on. Make sure you check the README file when you're starting to help out on a project, because we have it in there for each project.

For example, Shinta Mani Wild has this setup in the README: 
![image](https://user-images.githubusercontent.com/5694308/67547982-c8bc9500-f72a-11e9-940e-7a31a0bd1192.png)

So, in your terminal, first run this to install all the necessary files: 
```
yarn install
```

![image](https://user-images.githubusercontent.com/5694308/67066711-e96e7300-f19d-11e9-869a-650bd28c5110.png)

Then to run a local server, run: 
```
yarn run serve
```
![image](https://user-images.githubusercontent.com/5694308/67066645-a8765e80-f19d-11e9-9978-34aa36c7cf95.png)

Which will give you a link that you can use in a browser to test locally.  

![image](https://user-images.githubusercontent.com/5694308/67066677-cc39a480-f19d-11e9-9dc5-bb0c69e10c82.png)

The Why Not Earth repo does the same thing, but has a different set of dependancies: 
![image](https://user-images.githubusercontent.com/5694308/67552640-a714db00-f735-11e9-92bc-10fd2468b1c7.png)


## Create A Branch
Github uses _**branches**_ to manage all those changes that are happening from different sources. These branches help you version control your project by separating them into different work spaces for different purposes. 

The default, central branch of every project is called the **_master_** branch. Ultimately, all the code for features that needs to be in the project is going to end up in the _**master**_ branch. _However_, we can't have someone make a mistake that completely **DESTROYS** the master code, no no no no no. 

To make sure that doesn't happen, we create our own branches to make individual changes for individual features. Then, you _**merge**_ these branches into another branch. 

What happens during a _**merge**_? The changes you've made to your local files in one branch are updated into the branch you want to add things to. We merge our changes into a _**staging**_ branch, where changes are tested before our developers merge the **_staging_** into the _**master**_ branch where all the good code is safe and sound. You as a contributor don't get to make changes to the master branch. Sorry. 

You create branches by making a copy of the master branch. So, if you want to create a new branch called _change-name_:
```
git checkout -b change-name master
```

When you want to switch to another branch you've already made, let's say, _delete-image_, run: 
```
git checkout delete-image
```

To see a list of all the branches you currently have running or are currently in, run: 
```
git branch
```

It should look something like this: 

![image](https://user-images.githubusercontent.com/5694308/67066768-20dd1f80-f19e-11e9-9bf5-3960d399e5b0.png)

Now, _change-name_, the branch you just created, exists, but only in your local repository. So at this point, Github (and the rest of the team) doesn't know this branch exists. Later on, you'll need to **_push_** this branch so other people can see that you're doing great work. 

For our projects, we use an "x-y-z" naming scheme for our branches. X is the issue number, Y is the action (add, fix, hotfix, change, remove, security), and Z is the subject. For example: 224-fix-scrollbar-in-iphone would be an AMAZING branch name. Do this: 

[Branch Naming Convention](https://github.com/whynotearth/foodouken.com/blob/master/CONTRIBUTING.md)

## Pull Up-to-Date Changes 

Right now on your computer you have a local repository, which is just a copy of Why Not Earth's repository. Since we also have _tons_ of other contributors, your local repo might be outdated already.

So, right before you make any file changes, you're going have to _**pull**_ the latest changes from Why Not Earth's repo to update your own local repo.

For Why Not Earth generally, we pull from _**staging**_. So, you'd move yourself into the _**staging**_ branch by running this: 

```
git checkout staging
```

Then, get the latest changes by pulling. To get the latest changes from Why Not Earth's repo, you run: 
```
git pull
```
If there are changes in your local repo that aren't updated, you'll see what has been changes as an output. 

If it's all updated, you'll see this: 

![image](https://user-images.githubusercontent.com/5694308/67063455-19fbe000-f191-11e9-8b14-7e1004e82e72.png)

Now, your local staging branch has the latest and greatest, but what about your other local branches? What about _change-name_??? To update your local branch, go to that branch first. For example purposes in this guide, it's _change-name_ : 
```
git checkout change-name
```
Then merge it to bring in the latest changes: 
```
git merge staging
```
Here, you'll be able to see if any of your changes are conflicting with someone else's changes on the same file, and you'll be able to resolve that here. 

## Make your code changes

Choose your favorite **_text editor_** and make the changes you need for the issue you're working on. Sublime. Vim. Visual Studio Code. Use your favorite. I don't care. 

If you use Visual Studio Code, install Vetur, stylelint, prettier and eslint extensions.

Before anything, let's make sure you're hanging on to the right branch, our good old friend _change-name_.
```
git checkout change-name
```

As you're making your changes, keep in mind to maintain the style of coding, naming system, spacings, and other little coding things. 

Make sure you save the file. Save it. Save it. 

Save.

It. 


## Commit Changes
You've made some _fine_ changes to the code. Good job, you _1337 h4x0r_, you. 

Now at this point, no one knows about the changes you've made. We've gotta send your masterpiece to the interwebs to be appreciated. To do that, we first label and highlight the changes you made through a _**commit**_. After you've finished editing your files in your _**text editor**_, save it and run this in _**terminal**_:

```
git status
```
You'll see an output with a section that says: 
```
Changes not staged for commit
```
It'll show a list of files you've modified, with some possible next steps you can take. One of these files we're gonna call "**youdidstuff.css**". This is Git going: "Uh. You changed some stuff. Idk what yb ou want to do with it but you changed some stuff." 

So, what you want to do is first stage the files you've changed. So, to stage **youdidstuff.css**, run this:
```
git add youdidstuff.css
```
Do the same for any other files you've changed, just change **youdidstuff.css** to the name of the file you want to add. 

Once you've confirmed that you've added all your files, run your commit with a brief description of what the changes made are about after the -m: 
```
git commit -m "I did some stuff, and now they need to be added."
```
This will bookmark all these changes together as one action to keep a record of what change you made, and for what reasons. 

## Test Locally 
You need to make sure that your code changes actually work before you add any of your changes into the main repo. To do that, you need to test your code.

Since you already started a local server earlier, all you have to do is save your code, and then refresh that browser window to see your changes. 

![image](https://user-images.githubusercontent.com/5694308/67066677-cc39a480-f19d-11e9-9dc5-bb0c69e10c82.png)

If you've accidentally closed that window, or if you've stopped working for a bit and picked it back up, you can always run: 
```
yarn run serve
```
again so your local server starts up again. Remember to navigate to your local repo folder first in terminal before you try to run the local server!

## Push Changes
So far you've only been doing everything on your branch in your local repo. _**Pushing**_ your branch into your Github fork turns your edits into reality. Without doing this step you won't be able to make a pull request and your changes won't happen. 

Let's first make sure we have the latest changes from main repo by running these: 
```
git checkout staging
git pull
git checkout change-name
git merge staging
```
Now, if this is your first time pushing this branch, you can push your changes to origin with this command. Remember, **_origin_** is Git's default name of your fork. We're using _change-name_ as our example branch again here: 
```
git push -u origin change-name
```
This command designates where to push to while pushing into your fork. For any pushes on the same branch in the future, git already knows where to push to, so just run: 
```
git push
```
Now, other people can see the changes you've made on your own fork on GitHub. 



## Send Pull Request
A _**pull request**_ is a request to have your code reviewed by a developer on the team. Once they've checked that your code is spotless, they'll merge your code with the Why Not Earth repository and your changes will be forever memorialized in a Why Not Earth project. 

You can go to the project's repository on github and click "**New Pull Request**" 

![image](https://user-images.githubusercontent.com/5694308/66634795-0653f500-ec38-11e9-9899-c3cc0905b533.png)

Then, you can choose which branches you want to pull to and from. The base is the branch you want to compare to to prepare for merging. Instead of merging directly into **_master_**, we usually merge to **_staging_**, where we test and play around with our features until things get serious. Then, our developers make it official by merging everything on to _**master**_. 

![image](https://user-images.githubusercontent.com/5694308/66635336-3059e700-ec39-11e9-9230-2f86182114b0.png)

![image](https://user-images.githubusercontent.com/5694308/66636043-9bf08400-ec3a-11e9-9a52-2710863a49b8.png)

Compare the two branches: **_staging_** and the branch you've been working from, let's say its _change-name_. If Github says there are no conflicts and you can merge it, then give your pull request a descriptive title and in detail comment what changes you made to your files, as well as linking the _**issue**_ you were working on (usually it's something like #143). I guess you can also talk about your day. 

Something like this. Maybe more detailed. _**Who the hell wrote this???**_

![image](https://user-images.githubusercontent.com/5694308/66638038-6fd70200-ec3e-11e9-90ba-f1fe2ccb886d.png)

...

Me. It was me.
Don't be like me.

Here's a better one. 

![image](https://user-images.githubusercontent.com/5694308/66976119-ed7d9080-f0ca-11e9-9365-3efb56f7b6bb.png)

When you're done, just click "**Create Pull Request**", and you can even request your favorite developer to review your changes. Once you've made the pull request, all you have to do is wait for it to get approved!

## Delete the Branch
We don't like reusing branches. It makes me really confused and I don't like it. So, once you're done with your changes for your specific issue, make sure you delete the branch you created. 

"Well," you ask, "What if I want to make similar changes? Can't I just use that branch again?" 

**_No. Make a new goddamn branch, you heathen. It's free._**

Moving on. 

You can delete your branch directly on the "**Delete Branch**" button within Github.

![image](https://user-images.githubusercontent.com/5694308/66632831-8e83cb80-ec33-11e9-8a8b-034313b28123.png)

Please don't delete the wrong one. I'll cry. Our developers will cry. In general, at this step, don't touch **_staging_**, don't touch _**master**_. 

Or, you can go to your command line and delete _change-name_ in your fork by running: 

```
git checkout staging
git branch -D change-name
git push -d origin change-name
```
Goodbye, _change-name_. Goodbye. 

Here's an example of me deleting a branch I misspelled. 
![image](https://user-images.githubusercontent.com/5694308/67066818-4ff39100-f19e-11e9-9926-2d4ee6ecaf66.png)

# Fetch

Ok so now you are GIT expert! You will have at some point, for one reason or another, deleted the branch you are working on locally. That's great if you no longer need it.  However, at some point, possibly during a code review,  you'll be asked to make some changes to your code.  

"Great news, there's no better way to learn! -Chris". 

Thank you, senior dev overlords!

Instead of creating a new branch and pollute the git process environment with an unnecessary NEW branch,  use "fetch" to get the branch in question to push your changes to.  

https://stackoverflow.com/questions/44770836/editing-a-branch-in-git

In your local work directory enter:

git fetch origin "branch name from github you wish to make changes to"

git checkout "branch name from github you wish to make changes to"

Then do your edits, follow steps previously covered in the guide(add & commit) and when finished do:

git push origin "branch name from github you wish to make changes to"

Tada!

## Done!
You're officially done! Go look at your contribution and celebrate as you like. Chocolates, beer, champagne, puppies, the works. I usually take some time to pointlessly refresh the page and relish the fact that I did something useful. Happiest time of my life. Try it. 

# Congrats, you've contributed to Why Not Earth! 
Go get your cookie reward from Chris. Then go back to the project and look for more issues to help with. We've got tons of work <3 

# EXTRA
Here are some suggested resources to get up and running with Vue.js faster:  

[Vue Crash Course Video](https://www.youtube.com/watch?v=Wy9q22isx3U&t=371s)

[Vuex Crash Course Video](https://www.youtube.com/watch?v=5lVQgZzLMHc)

[Vue and Tailwind CSS short and sweet Tutorial](https://dev.to/lukeocodes/using-tailwind-css-with-vue-js-b1b)