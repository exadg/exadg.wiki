# Working with git (for beginners)

This page is meant as a very basic introduction for users new to git, see also [git-handbook](https://guides.github.com/introduction/git-handbook/) for an introduction and the following [git-docu](https://git-scm.com/docs/) for details. In particular, it is generally recommended to work with branches, which is not shown here for simplicitly.

### Preparations:

In a first step, fork and clone the **ExaDG** project as described [here](https://github.com/exadg/exadg/wiki/Installation).

If not already done, add a remote in order to ease the workflow

```bash
git remote -v
git remote add exadg git@github.com:exadg/exadg.git
```

Then, get recent updates of the **ExaDG** project via

```bash
git fetch exadg
git rebase exadg/master
```

### Developing:
```bash
# update your master branch according to exadg/master as described above
git checkout -b development_branch
```

### Formatting of files:

Run *clang-format* for all files that have been changed, e.g.,

```bash
cd $WORKING_DIRECTORY/exadg/
git status
clang-format -i changed_file.cpp
clang-format -i new_file.h
```
Alternatively, use the script *indent-all* provided by **ExaDG**, which automatically fixes the indentation for all files that you have touched
```bash
cd $WORKING_DIRECTORY/exadg/
./contrib/utilities/indent-all
```
Note that it might be necessary to adjust the path to clang-format at the beginning of the script.

### Committing and pushing changes:

Get an overview of what has been changed and add/commit. The following commands are used alternatingly

```bash
git status
git add changed_file.cpp new_file.h
git commit -m "a message describing what has been done/changed"
```
and finally push

```bash
git push origin development_branch
```

### Contributing to **ExaDG**:

To contribute to the **ExaDG** project, start a pull-request on [**github**](https://github.com/) and select the correct branches for the *head* and *base* repositories.

### FAQ's

#### Help! I messed up and want to get a clean master?
```bash
git branch -d master
git checkout exadg/master
git checkout -b master
```
#### How do I remove a file that has been added with ``git add``?
```bash
git reset <FILE>
```

#### Help! I used ``git pull`` and pushed an unwanted merge commit to the remote repository?
```bash
git log
# select <commit> before merge commit
git checkout <commit>
git checkout -b development_branch_fix
git push -f origin development_branch_fix:development_branch
```

#### How do I delete a branch?
```bash
# Deletes branch if merged
git branch -d develoment_branch 

# Forces deletion
git branch -D develoment_branch 

# Deletes remote branch
git push <repository> --delete develoment_branch 
```

#### Git ask me for my name and email address?
See [here](https://github.com/dealii/dealii/wiki/Indentation#commit-authorship) for more information. Do fix this problem, edit your `~/.gitconfig` file.