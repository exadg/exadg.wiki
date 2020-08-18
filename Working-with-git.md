# Working with git (for beginners)

This page is meant as a very basic introduction for users new to git, see also [git-handbook](https://guides.github.com/introduction/git-handbook/) for an introduction and the following [git-docu](https://git-scm.com/docs/) for details. In particular, it is generally recommended to work with branches, which is not shown here for simplicitly.

In a first step and to ease the workflow, add **exadg** as remote name (if not already done)

```bash
git remote -v
git remote add exadg git@github.com:exadg/exadg.git
```

Then, get recent updates of the **exadg** project via

```bash
git pull exadg master
```

#### Formatting of files:

Run *clang-format* for all files that have been changed, e.g.,

```bash
cd /working_directory/exadg/
git status
clang-format -i changed_file.cpp
clang-format -i new_file.h
```

#### Committing and pushing changes:

Get an overview of what has been changed and add/commit. The following commands are used alternatingly

```bash
git status
git add changed_file.cpp new_file.h
git commit -m "a message describing what has been done/changed"
```
and finally push

```bash
git push
```

#### Contributing to **exadg**:

To contribute to the **exadg** project, start a pull-request on [**github**](https://github.com/) and select the correct branches for the *head* and *base* repositories.