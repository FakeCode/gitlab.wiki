#My git lab & Cheat

### 1 Log:
* git log -n 1
* git log --since=2016-01-12
* git log --until =2016-01-12
* git log --grep="init"
* git log HEAD // this point the tip

### 2 Add:
* --adding it in staging index
* git add file.txt
* --to add all
* git add .

### 3 Status:
* git status

### 4 Diff:
* git diff --staged (for stagging)
* git diff --cached (for stagging)
* git diff filename
* git diff (only from working)
* git diff --color-words file name

### 5 Move/Rename:
* create dir and move file
* 1) md dirname
* 2) git mv filetomove dirname/[filetomovewitholdname or mayhave new name]
* git mv oldfilename newfilename //file rename
* git rm filename //remove



### Cheat

* //ammend recent commit
* //may for additional changes in same file or change in message for last commit
* git commit --amend -am "asdafa"
* git reset HEAD [filename] // this will bring file from stage to working
* git checkout [foldername/filename/branchname]
* git checkout -- filname // stay in same branch or don't do for branch
* git commit -am "message" // commit all and message
* git checkout . //remove all the changes in track files
* git clean -fxn //remove all the chagnes including new file or untrack files

* checkout for specfic version, amend is only for last commit.
* git checkout sha[10 digit enough for specific version] -- [filename]
* like git checkout 123asdf3423 -- filename.txt //-- curent branch


* git diff --staged
* git revert sha

* copy your last commit before reset to any point
* git reset --soft//only head pointer
* git reset -- mixed sha // change head and stage
* git reset --hard // change all inc working

* once we add a file in repository and try to ignore it
* then we have to remove it from repository
* git rm --ccached filename.txt

* git clean -n/-f /// clean all files folder not in repository

* to add empty folder
* need to add .gitkeep file
* in it and add it in repository



* git config --flobal core.ecludesfile // ignore all the file listed in .gitignore_global


* git log --oneline --graph --decorate --all
* //graph give u branch

* git log Mastet^
* //^ this give you parent
* git log Head~1
* //this will give u 1 reference before head

* git show
* git ls-tree [sha/filename etc]

* git diff [sha]
* //this will compare current with that sha commit
* git diff [sha]..[sha1] filename
* //compare file between those dha or commit

* git diff -w [sha]..Head filename
* //w ignore space


* create and switch branch
* git checkout -b branchname
* ///check on which branch
* git branch


* git branch --merge // way to compare branch with other branch


* rename branch
* git branch -m oldbranch newbranchname
* //branch compare
* git diff branch1 branch2

* add branch
* git branch branchname
* delete
* git branch branchname -d



* clear all stashes
* git stash clear


* delete stash without commit or doing anything
* git stash drop <stashname>


* pull stash or work in stash again
* git stash pull <stashname> // if stashname is not given then it will pull first one
* //pull will remove item from stash
* git stash apply// it will fetch top from stash but keep it in stash




* stash is available in all branches

* git stash show -p <stash@{0>// <stash name in a list> , -p will list detail
* to list stash
* git stash list


* when you want to switch branch without commit then use stash
* git stash save "message"

* to list both local n remote
* git branch -a


* Remote:

* make a copy of remote
* git clone <url>

* git remote <origin> <url> //<origin> is alis
* git remote rm <origin> // delete remote

* to list remote branch
* git branch -r



* git remote -v //fetch push details


* update your local from remote
* git fetch <origin> // if only one origin then you can use git fetch


* push with tracking use -u
* git push origin -u // this will track if you want to work it after some time in that version



* this will move all commit or pointer in a linner, to clear history
* https://www.atlassian.com/git/tutorials/merging-vs-rebasing/conceptual-overview

* Rebase
* git rebase [branch]

* Squash and merge is usesful to consolidate your all comment and merge
* git merge --squash

