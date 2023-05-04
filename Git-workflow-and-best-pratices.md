## Reminder

On Piwigo we typically have two active branches:

-   `trunk` holds the main source code with features for the next major
    version
-   `2.7` (in instance) holds the source code of the current major
    version, only bug fixes and minor features are pushed to this branch

As the SVN concept of branches is very loose we used to develop either
on `master` or `2.7` and then merge specific commits to the other branch
if needed. This concept is totally applicable in Git, it's called
**cherry pick**.

**But this is not how Git is supposed to work.** Git tends to track
every changes, and links them to others, and because **cherry pick**
basically forge a new commit from another one, a part of the history is
lost.

## Workflow

The workflow we follow is based on Git flow as described by Vincent
Driessen in his excellent article [A successful Git branching
model](http://nvie.com/posts/a-successful-git-branching-model). But with
important changes because of our way to work and the translation
process.

![git-workflow-by-mistic](https://user-images.githubusercontent.com/9326959/236259299-a0110489-354a-4a0b-9d8d-c1a6dbed346c.png)

**Don't worry** it's simpler that it appears.

#### `master`

Contains the latest **development** code. It's like the `trunk` on
Subversion. **It is advised to only make small commits on this branch**,
prefer using a `bug/` or `feature/` branch.

#### Release branches (`2.7` for instance)

Contain the code of a specific major version and all its minor versions.
It is initiated by a single commit making necessary changes (version
change, production config, etc.). Like `master` **it's advised to only
make small commits on this branch**.

Remember that we NEVER make database changes in minor releases, neither
we add translatable strings.

Minor releases are tagged on the release branch.

The current release branch is merged into `master` just after a new
release.

#### `bug/`

Are used to... fix bugs. Create one bug branch by bug. It should be
named after a specific issue number (eg: `bug/1324`).

If the bug has to be ported to the current release branch, then you must
init the bug branch from the release branch, and **NOT** from `master`,
otherwise you won't be able to merge it.

Once the fix is ready, merge it to the branch from where you started
(`master` on release branch).  
You notice that, unlike Vincent Dressen, we do not always merge bug
fixes in `master` but in the current branch, which is then merged back
into `master` when ready.

Don't forget to delete the branch locally and remotely when finished.

#### `feature/`

Almost the same as `bug/` but for new features. It can be named after a
specific issue number, or an arbitrary name for unlisted features.

Like bugs, feature branches that will be merges to the release branch
must be init from the release branch, and not from `develop`.

Please note that it's very rare to develop new features on the release
branch.

Don't forget to delete the branch locally and remotely when finished.

#### `translation`

This branch is only used for translations committed by Lexiglot and has
a special behaviour.

Most importantly the `translation` branch tracks the `master` branch.
Which means you have to merge `master` to `translation` after merging a
feature which add new language strings.

Because `translation` is tracking `master`, it cannot be merged to the
current release branch. It's the only case where we use cherry-picking
(kinda) to apply new translations to the release branch. This is only
done before a release.

## Best practices

These are some random advices you **should** apply in order to have a
clean Git history.

### No fast-forward

When merging a branch into another, the default behaviour of Git is to
fast-forward it, that means if no changes has been made on the target
branch, the source branch will simply disappear from the tree, making it
difficult to localize merging point.

By adding the `--no-ff` option to `git merge` you will force Git to
create an technical commit when merging.

<img width="504" alt="git-merge-no-ff" src="https://user-images.githubusercontent.com/9326959/236259756-a66dbc52-397f-42a3-8bc9-f8dc3122ad51.png">

This is of course not always required, it's up to you to evaluate if a
specific set of commits belongs to a separated branch, but don't forget
than the branch will still be visible if someone else committed in the
mean time.

### Rebase when pulling

Say you commit on branch A, and Bob also committed on branch A, and he
pushed the branch to the central server. Then you want tu push your
commit: Git will refuse to it, he will ask you to pull the remote
branch. Ok so you do a `git pull`. If you are lucky there won't be any
merge conflict and you will be able to push.

But this will create a one-shot branch, and a new commit "Merge branch
'master' on 'master'". And this is a complete mess!

The fact is `pull` is a shorthand for `fetch & merge`. But you don't
want a merge, you want to apply your modifications after the ones of
Bob.

The solution is to use the `--rebase` switch, which will try to reapply
your commits at the end of the tree.

Say we are working on the branch 2.7, the command is:
`git pull --rebase origin 2.7`

And that's it! Much cleaner.

Of course you may have conflicts during the rebase and have to manually
solve them, like a normal merge.

**This is only for when you directly commit to `master` or `2.7` !** If
you are working on a feature you must not perform a rebase.

### Atomistic commits

A golden rule is "commit often, push once". That mean you should make
small commits, assigning a very single issue, and push everything when
you are really sure it's ready.

You can even pause your work on a branch, go to another one, commit a
bit more, return to the first one, finish your work, and finally push
everything.

Don't forget some very handy tools of git to help you to craft "perfect"
commits:

-   `stash` to store your current modifications and clean your working
    copy
-   `stage -p` to stage only some parts of a file
-   `squash` to regroup sequential commits into one
-   `commit --amend` to modify your latest commit

(You must not abuse of these last two, only use them for correcting
typos, and this kind of things.)

All this "rewriting history" can be done when you work locally, once you
pushed everything on Github, it's too late. Hence the "push once".

## Examples

### I want to fix a bug / add a new feature

Also read [My feature changes the
translations](#my_feature_changes_the_translations).

#### The bug is small and does not require a branch

    1. switch to current release branch (or master)
    git checkout 2.7

    2. commit things
    git stage ...
    git commit ...

    3. merge to develop (if branched from 2.7)
    git checkout master
    git merge 2.7

#### The bug/feature will be available in the current release

    1. switch to current release branch
    git checkout 2.7

    2. start the new branch
    git checkout -b bug/1234

    3. commit things
    git stage ...
    git commit ...

    4. merge to current release
    git checkout 2.7
    git merge bug/1234 --no-ff

    5. merge to develop
    git checkout develop
    git merge bug/1234 --no-ff

    6. delete the branch
    git branch -d bug/1234

#### The feature will only be available on develop

    1. switch to develop
    git checkout develop

    2. start the new branch
    git checkout -b bug/1234

    3. commit things
    git stage ...
    git commit ...

    4. merge to develop
    git checkout develop
    git merge bug/1234 --no-ff

    5. delete the branch
    git branch -d bug/1234

#### My feature changes the translations

**Note :** if possible, don't add new translatable strings to the
current release branch.

Once the feature has been merged to `develop` :

    1. merge develop into translation
    git checkout translation
    git merge develop --no-ff

    # DO NOT merge translation into develop

### Create a new release

    1. merge translations as described in "My feature changes the translations"

    2. apply translations to release branch
    git checkout 2.7
    git checkout translation -- language/**
    git stage -A language/
    git commit -m "Merge branch 'translation'"

    3. prepare the release
    git stage ...
    git commit ...

    4. merge to master
    git checkout master
    git merge --no-commit 2.7
    ##### RESTORE development version constant (eg: 2.8.0beta1)
    git stage include/constants.inc.php
    git commit # no need for message)

    5. tag (on 2.7)
    git checkout 2.7
    git tag -a 2.7.5 -m "Release 2.7.5"
