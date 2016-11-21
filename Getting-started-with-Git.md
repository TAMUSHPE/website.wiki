Git is a software that allows you to keep track of changes made to a project over time. Git works by recording the changes you make to a project, storing those changes, then allowing you to reference them as needed.

# Following resources are really good for getting started with git or github.com
* [Github Windows GUI](https://desktop.github.com/)
* [Github getting started](https://guides.github.com/activities/hello-world/)
* [Code Academy Tutorial](https://www.codecademy.com/learn/learn-git)
* [codeSchool Tutorial](https://www.codeschool.com/courses/try-git)
* [Installing git all OS's](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)  
* [Windows detailed install instructions](https://help.github.com/desktop/guides/getting-started/)
* [Windows git UI commands](https://help.github.com/desktop/guides/contributing/)
* [More details if wanted](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
* [Nice verison of below] (http://rogerdudler.github.io/git-guide/)
* [Other Tut getting Started] (http://readwrite.com/2013/09/30/understanding-github-a-journey-for-beginners-part-1)
* [Youtube Git Basics](http://www.youtube.com/watch?v=8oRjP8yj2Wo&list=PLg7s6cbtAD165JTRsXh8ofwRw0PqUnkVH)
* [Youtube channel](http://www.youtube.com/GitHubGuides)

# Useful Cheat Sheets:
* [offical github cheat sheet](https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf)
* [unoffical cheat sheet](http://www.git-tower.com/blog/git-cheat-sheet/)

# Quick commands you will use:   
**git init** creates a new Git repository  
**git status** inspects the contents of the working directory and staging area  
**git add** adds files from the working directory to the staging area  
**git diff** shows the difference between the working directory and the staging area  
**git commit** permanently stores file changes from the staging area in the repository  
**git log** shows a list of all previous commits  

# Usual workflow:  
After [installing git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)  
and [logging in](https://help.github.com/articles/set-up-git/#platform-windows)
### 1. clone repository   
#### Terminal:  
**git clone [url]**  
Downloads a project and its entire version history  
#### GUI:  
[Link](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-desktop/)

Do some changes or Depending if we use branches

### 2. Store Changes in local Repo  
#### Terminal:  
**git status** (You don't have to do this, this is to see what has changed)  
Lists all new or modified files to be commited  

**git add .** A.K.A **git add [file]**  
Snapshots the file in preparation for versioning
if you use the '.' instead of replacing [file] with name of file example **git add james.txt**  
the '.' adds all files

**git commit -m "[descriptive message]"**  
**git commit -m "Title" -m "Description .........."**  
Records file snapshots permanently in version history
#### GUI(Yes the GUI does a lot of this stuff for you):  
[Link](https://help.github.com/desktop/guides/contributing/committing-and-reviewing-changes-to-your-project/)

### 3. Save Changes Online
#### Terminal:  
**git push [alias] [branch]**  A.K.A usually **git push**  
Uploads all local branch commits to GitHub  
You will then probably be asked for ur username  
and password  
#### GUI:  
[Link](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-desktop/)  
This is represented as the Sync stage in the GUI

### Possible other flow
[![https://gyazo.com/e4173a8ee170cc6935e2139351e3c468](https://i.gyazo.com/e4173a8ee170cc6935e2139351e3c468.png)](https://gyazo.com/e4173a8ee170cc6935e2139351e3c468)