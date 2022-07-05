# What is Github?

![image](https://user-images.githubusercontent.com/56227725/176971482-ed6a929c-580d-4e99-a782-3e54334c126c.png)

Github is a platform that allows developers to track and collaborate on coding projects (otherwise known as **repositories**). Once a user creates an account, they can install the **[git](https://git-scm.com/downloads)** command line or [Github Desktop](https://desktop.github.com/) to create, retrieve, or modify their repositories. For example, every FTC season, Wolfpack Machina must create a code repository containing all the necessary code to be uploaded to the robot. Once that repository is created, members can retrieve (otherwise known as "pull") that repository to their own computers in order to work on it. When someone wishes to save their progress they can simply upload (otherwise known as "push") their modified changes so that others can see them. In this section, I'll walk you through on how to create a Github account and then aftewards we'll focus on three main features: **pushing**, **pulling**, and **forking**. By the end of this section you should have forked and pulled your very own version of the CodeCamp22 repository!

# Making a Github Account

1. Go to [https://github.com/](https://github.com/)
2. Click **Sign Up** in the top-right corner
3. Enter in your information and follow along with the funky instructions

# Forking the CodeCamp22 Repository
What is forking? I'm so glad you asked! A fork is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project. Here's what I mean...

The CodeCamp22 repository is under the Brickwolves (waringrobotics) Github profile. (You can find it here: [https://github.com/Brickwolves/CodeCamp22](https://github.com/Brickwolves/CodeCamp22).) Since you do not have edit access to the CodeCamp22 repository, you can simply make a copy of the repository, and then edit your own copy. That way your changes do not affect the original Brickwolves version.

1. Navigate to the CodeCamp22 repository: https://github.com/Brickwolves/CodeCamp22
2. In the top right corner of the screen you'll see a button named **Fork**, click it.

![image](https://user-images.githubusercontent.com/56227725/176972225-cdca93c0-070c-411c-b97a-6d92e1fc5d27.png)

3. Click **Create Fork**

![image](https://user-images.githubusercontent.com/56227725/176972948-739a7d37-ab08-47ca-b0e7-50da976ee043.png)

4. Admire how simple that process was!

# Pulling the CodeCamp22 Repository
What does it mean to **pull** a repository. Pulling means retrieving a repository. For example now that you have created your own copy/fork of the CodeCamp22 repository, you can pull that code to your computer so that you can work on the code in an IDE. There are two methods for doing this: Git command line or Github Desktop. There should be a green button on your newly forked repository labeled **Code**. Click it.

![image](https://user-images.githubusercontent.com/56227725/176973086-0beefa60-8ace-45fc-83d9-1c9ae58890a6.png)


## Github Desktop

Github Desktop is an application that gives you MOST of Git's features but with an actual user interface. It's also a bit more beginner-friendly. 

![Github Desktop Clone](https://user-images.githubusercontent.com/90477271/177367287-ab059581-9933-4f61-aac0-77d9c27967bb.png)

1. Open Github Desktop and sign in
2. In the top left, click File > Clone Repository
3. Assuming you've signed in, you should see your repository appear under **Your repositories**. Please click the one labeled: **\<your-username\>/CodeCamp22**. 
4. Click **Clone**
5. Then you can open Android Studio and open your project



## Git Command-Line-Interface (CLI)

1. Open up a terminal or command prompt on your computer (you can do it by searching in Spotlight or the Start menu for mac and windows respectively)
2. You can invoke git commands by using the prefix **git**

![image](https://user-images.githubusercontent.com/56227725/176973237-e0b730d2-f42a-4aac-abad-7533b8bc9595.png)

3. If you haven't used a terminal or command prompt before, it's basically an application that allows you to navigate your computer's file system and run commands using just text-based input. For example, you can navigate between folders using the `cd` command ('cd' stands for Change Directory). Additionally, the `ls` command will 'list' all files in your current directory, and `pwd` will 'print' the 'working directory' (the one you're currently in). Try out these commands and correlate what you see with Finder (for mac) or File Explorer (for windows). You can open up these applications by searching via Spotlight or Start bar.
	1. Type in `pwd` to find what directory you're currently in.
	2. Type in `ls` to list your files in that directory. 
	3. Once you're done, please 'cd' to the Documents/Github by typing in the following: `cd ~/Document/Github`.

![image](https://user-images.githubusercontent.com/90477271/177354149-31cbb6ad-9f3a-4f45-ab7e-e44bf6787411.png)





