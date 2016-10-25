# Welcome to the gitlab wiki!

### Move/Rename:
* create dir and move file
* 1) md dirname
* 2) git mv filetomove dirname/[filetomovewitholdname or mayhave new name]
* git mv oldfilename newfilename //file rename
* git rm filename //remove

### Diff:
* git diff --staged (for stagging)
* git diff --cached (for stagging)
* git diff filename
* git diff (only from working)

### Status:
* git status

### Add:
* --adding it in staging index
* git add file.txt
* --to add all
* git add .

### Log:
* git log -n 1
* git log --since=2016-01-12
* git log --until =2016-01-12
* git log --grep="init"
* git log HEAD // this point the tip