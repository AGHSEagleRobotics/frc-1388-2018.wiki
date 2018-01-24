This page describes best practices for branching in git.
Git is a flexible tool that can be used in many different ways.  This best-practices guide applies to the way git is used by Eagle Robotics.

Note that this is not a tutorial on getting started with git, or even getting started with branching.  This page assumes at least a basic knowledge of how to use git, and branch in git.

## Git, GitHub, TortoiseGit - huh?

We use git in conjunction with GitHub and TortoiseGit.

**Git** is the underlying tool that ties them all together, and provides the basic services.  

**GitHub** is a cloud-based git server, and we use it to maintain our central repository.  That means that all local copies of our git project are synchronized with the repository on GitHub.  In our usage, GitHub is referred to as the "remote", and the remote is named "origin".  Thus, any branches you see prefixed with "origin/" are actually on the GitHub copy.  The importance of understanding the distinction of local vs. remote branches will become clear when you understand that a local and remote branch with the same name (for example, master and origin/master) are really two distinct branches - branches that track each other but are separate.  To sync your local repository, you _pull_ changes from the remote, and _push_ changes back to the remote.  More below.

**TortoiseGit** is a Windows shell extension which provides a relatively intuitive interface to git commands you use on your local copy of the repository.  Most of your git work will be done through TortoiseGit, but this page assumes a basic knowledge of using TortoiseGit.

## Why branch?

Branching provides a clean way to separate your work-in-progress from other developers.  This is important when you consider that your code won't necessarily work right, or even build cleanly, until you've had a chance to test and debug it.  Meanwhile, you want to be able to commit changes (checkpoints) without clobbering everyone else's progress.

Now, you could use your local master branch for your development, and only push it to GitHub when you're ready.  However, that limits what you can accomplish, and isn't an optimal workflow.  Instead, you should use separate development branches for your local work.  In the context of git, the ideal approach is to create a branch for each development task or feature, do your work there, then merge your changes back to master.  That way, you can have as many development branches as you need, and you can push your development-in-progress to GitHub without interfering with anyone else's work.

## Branching in Git

Git handles branching a bit differently that most [version control systems](https://en.wikipedia.org/wiki/Version_control).  While the concept and reasons for branching are the same, the mechanism is different - enough so that it warrants a brief discussion.

In many VCS's, branching is accomplished by creating a copy of your project in the repository, which is tracked as a branch to facilitate merging changes back and forth.  You typically only retrieve one copy (branch) of your project from the repository to your working directory at a time.  When you want to merge changes, in either direction, you specify which files/folders you want to merge, as files are (usually) managed independently.

Git is quite different.  In git, you branch and merge the entire repository at once.  In other words, any given view of the repository (different commits or branches, for instance) will only show you one copy of your project.  Thus, there's no option to branch or merge single files - it's all or nothing.  This is a rather different way of thinking than the way you handle branching and merging in other VCS's, and can be confusing when switching from one mindset to the other.  There's a learning curve, but once you're used to it, it's fairly easy to understand.  Git was intentionally designed this way:  a little less flexibility, but more simplicity and an efficient branching/merging mechanism.

## Mainline Model

Branching can become complex and ugly without proper management.  There are a number of common models for managing branches.  One that's fairly straightforward is sometimes call the mainline model.  In that model, you have one main branch - such as "master" - which is your main code line (sometimes also called "trunk", as in the trunk of a tree).  When you want to develop a new feature or fix a bug, you branch off of master.  When you're done with that task, you merge back into master.  Your team can have many branches at any given time, and things shouldn't get too confusing.  In this model, the master branch will be your "official" branch, and should always be tested and good to go.

Here are some best practices when using the mainline model.  Note that these are guidelines, not hard rules; but unless you know what you're doing and have a good reason, it's best to follow these practices to keep things more manageable.

* Always branch from master.  If you branch from another development branch, things start to get complicated, like a spider web of branches.

* Keep your branches short-lived.  Create a branch for each task.  In git, branches are cheap and easy, and when used properly, shouldn't become a burden.

* When your development task is complete _and tested_, you can merge it back to the master branch.  But before you do, make sure to merge the master branch into your branch and test again, to make sure there will be no surprises when you merge your changes back to the master branch.  Once you've tested your changes with the latest updates from the master branch, _then_ you can merge your changes back to the master branch.

## Working with GitHub

A couple common questions are:  
When should I commit?  
When should I merge?  
When should I push?  
When should I pull?

While there are no concrete answers to those questions, there are some best practices which will help you.

* You should commit your code often.  Any opportunity for a checkpoint is probably a good time to commit.  Not necessarily every 5 minutes, but every time you've made a notable change to your code.  At a minimum, you will generally want to commit at the end of each work day.

* Before you commit, you should always make sure your code builds, and you should always review your modifications.  When you review your changes, you will often find "temporary" changes to the code that you forgot to undo, typos, inaccurate comments, etc.  In some cases, you may need to commit a broken build to your personal development branch.  But do **not** commit or merge a broken build to the master branch, ever.  If you do, you'll be pushing your errors on anyone else who happens to pull in your broken code.

* Once in a while, it's a good idea to merge updates in the master branch into your development branch.  That way, your development won't be too far out of sync with the master branch.  (Note, some methodologies refer to this as rebasing.  **In git, [rebasing](#rebasing) means something else.** See below.)

* When you think you're ready to merge your changes back into the master branch, you should first test your changes.  Then merge the latest master branch into your branch.  Then test again.  Then, and only then, should you merge your branch back into the master branch.  While this might seem excessive, it will prevent merging your changes into master with someone else's changes that are incompatible with yours.

* After you've merged your branch back into the master branch, you can leave your branch alone.  When you have a new task, you can create a new branch.  If later you really want to reuse the branch you've already merged back into the master branch, that's ok.  But if you do so, make sure you merge the latest master branch back into your branch, so you're starting fresh with all the latest updates.

* You can pull from GitHub as often as you like.  There are a few times that you should make sure to pull, though:  
At the beginning of the work day.  
Before you branch or merge, and especially before you push.

* You should push your code whenever you want to publish your changes to the team.  At a minimum, you should generally push your changes at the end of each work day.  That way, your changes won't be confined to a local computer which you may not have access to later.  Please **do not** push if you've accidentally broken the master branch, though.  Fix it first, then push.  It's OK to push broken code that's on a development branch.  Typically you would only do that at the end of the work day, though.

## Example Workflows

Here are a couple example work flows that you might use.

### Normal development
1. Switch to the master branch
1. Pull from GitHub
1. Create your development branch, and switch to it
1. Do your work, committing when appropriate
1. Test your changes
1. Pull from GitHub
1. Merge the master branch into your development branch
1. Test your changes again
1. Switch to the master branch
1. Merge your development branch back to the master branch
1. Push to GitHub

### Experimental development
1. Switch to the master branch
1. Pull from GitHub
1. Create your development branch, and switch to it
1. Do your work, committing when appropriate
1. Test your changes

Now let's say you decide not to merge your changes back to master.  What happens?  No worries.  Your experimental development branch can sit here indefinitely, and won't get in the way.  If you decide later to use these changes, just pick up where you left off.  You may want to start by merging the latest master branch changes if it's been a while since you've done so.

## Respect History

There are a number of commands available in git that will allow you to change commit history.  For example: rebase, reset.  Unless you're an advanced git user and know what you're doing, **_don't do it_**.  There are a couple schools of thought with regard to changing commit history.  But unless you know what you're doing, you can cause some real damage.  And even if you know what you're doing, changing history means that you're losing some amount of information which could be valuable later.

In almost every case, you can "undo" or revert to an older version of code simply by copying the older code to your working directory and creating a new commit as usual.  That way, you'll keep a clear history of what happened.

## Advanced concepts

### Rebasing

The term "rebase" in git does NOT mean the same thing as it does in some other version control systems.  Specifically:

* The concept of rebasing in some contexts refers to updating a development branch with the latest changes in the mainline branch.  This is a good practice, as it keeps your development branch up to date with the latest changes.  You'll do that sooner or later anyway, so do it before the changes become challenging.

* In git, the **rebase** command performs functions which typically re-write history.  While this can be a useful feature for advanced users, it can mess up your commit history if not used correctly, and in any case results in commit history which doesn't exactly match what happened in reality.  This should only be attempted by experienced users.

### Git Book

For those who really want to learn a lot about git, there's an online book called, conveniently enough, the [Git Book](https://git-scm.com/book/en/v2).

## See Also

* [Using Git](https://code.google.com/archive/p/frc1388-2015/wikis/UsingGit.wiki), on the FRC1388 2015 archived Google Code site.
(Note: this page should be updated and added to this wiki.)