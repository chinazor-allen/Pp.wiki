# What is Git?

Git is a [free and open source](https://git-scm.com/about/free-and-open-source) distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
Git tracks changes to your source code so that you don’t lose any history of your project.

In this tutorial, you will learn the fundamental notions of Git and how you can host your code online on GitHub and share it with the world.

## Getting started
Make sure you have already installed Git locally on your working desktop. If not, go [here](https://git-scm.com/downloads) to download it.

### Tips:

 To check if git is already installed, open the Terminal and hit:

  ```git --version # output git version 2.20.1```

 To get the latest version of git:

 ```git clone https://github.com/git/git```
  
<br>    </br>
            
To start working with Git, we need to create (if it hasn’t been already) a directory (folder) for our project. 

* Open Command Prompt on your system by `typing Cmd` or `Command Prompt` on your windows search bar.
Notice a terminal window will open.

* Type the command below on your Terminal window:

```mkdir git-tutorial```

* Then, we move to the project with cd command:

```cd git-tutorial```

* We can now tell git to track changes in this directory by running

```git init```

Now, let’s try all of the above commands:

  
<br>    </br>

### Working locally
The working flow of git is very simple:

- Do some modifications
- Add them to git
- Create a commit (a snapshot)
- Push to Github
Let’s detail them one by one.       


### Let's Create a File and add it to Git
* Create an index.html and add some content.
`echo "Hello World" > index.html`   

* To See the content of the file run
`cat index.html`

* To see if git tracks our modification. On the terminal, type 
`git status`

* Git finds a file that is modified but not yet added for tracking. To do that, use 
git add <filePath>

### Create a commit
A commit is a version of your code at a given time, like a snapshot of your code. This can create by running the command below:
`git commit -m "Initial commit"`

### Update Changes to Github
You can push your changes to github by running the following command
`git push origin master`

<br>    </br>
<br>    </br>
> Note:
> It is common to name your first commit as Initial commit or First commit. For the next commits, make sure you give a good description so that you can easily remember what change you did in that specific commit.

<br>    </br>
#### Tip:
To edit the commit message of the current commit, use: git commit --amend command.

<br>    </br>
#### Assignment:
Add more content in your project and create the second commit.