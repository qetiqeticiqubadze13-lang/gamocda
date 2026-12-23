PS C:\Users\4518\Desktop\gamocda2> git init
Initialized empty Git repository in C:/Users/4518/Desktop/gamocda2/.git/
PS C:\Users\4518\Desktop\gamocda2> git config --global user.name "keti tsikubadze" 
PS C:\Users\4518\Desktop\gamocda2> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\gamocda2> git add .
PS C:\Users\4518\Desktop\gamocda2> git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

PS C:\Users\4518\Desktop\gamocda2> git commit -m "added html"
[master (root-commit) bb6eb26] added html
 Committer: keti tsikubadze <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 index.html
PS C:\Users\4518\Desktop\gamocda2> git branch
* master
PS C:\Users\4518\Desktop\gamocda2> git remote add https://github.com/qetiqeticiqubadze13-lang/gamocda.git
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from

PS C:\Users\4518\Desktop\gamocda2> git remote add origin master https://github.com/qetiqeticiqubadze13-lang/gamocda.git
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from

PS C:\Users\4518\Desktop\gamocda2> git remote add origin  https://github.com/qetiqeticiqubadze13-lang/gamocda.git      
PS C:\Users\4518\Desktop\gamocda2> git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
PS C:\Users\4518\Desktop\gamocda2> git add .                                                                           
PS C:\Users\4518\Desktop\gamocda2> git status
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   index.html

PS C:\Users\4518\Desktop\gamocda2> git commit -m "added index.html"
[master df2d49a] added index.html
 Committer: keti tsikubadze <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 20 insertions(+)
PS C:\Users\4518\Desktop\gamocda2> git branch
* master
PS C:\Users\4518\Desktop\gamocda2> git push -u origin master
info: please complete authentication in your browser...
PS C:\Users\4518\Desktop\gamocda2> git push -u origin master
info: please complete authentication in your browser...
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (6/6), 642 bytes | 642.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/qetiqeticiqubadze13-lang/gamocda.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\4518\Desktop\gamocda2> git status               
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\gamocda2> git add .                                                                     
PS C:\Users\4518\Desktop\gamocda2> git commit -m "added readme"    
[master 311a66a] added readme
 Committer: keti tsikubadze <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 114 insertions(+)
 create mode 100644 README.md
PS C:\Users\4518\Desktop\gamocda2> git branch                  
* master
PS C:\Users\4518\Desktop\gamocda2> git push -u origin master   
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 20 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 1.46 KiB | 1.46 MiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/qetiqeticiqubadze13-lang/gamocda.git
   df2d49a..311a66a  master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\4518\Desktop\gamocda2> 