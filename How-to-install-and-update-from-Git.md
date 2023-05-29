## Why should I care?
Automatic1111, its extensions and Stable Houdini use Git for updating purposes. But Git is not some "updating app", it's a version control system intended for collaborative work. It thinks that you're developer by default, not a user. This means that in some circumstances you can end up with a "locked" installation and you wouldn't be able to update it.

![image](https://github.com/stassius/StableHoudini/assets/35260274/e1d2530a-1c7c-496b-b9b4-27f07e408b2d)


## Basic terms
`Repository` or `Repo` - is a container where all the files and folders are stored. 

`Remote` - remote server where your repo is stored. For example Github.

`Local` - your local machine where the repo is cloned.

`Clone` - process of creating a local copy of a repository. Think of it as "installation".

`Fetch` - refresh remote files without installing them.

`Pull` - process of updating your local copy from remote. Think of it as "updating".

`Branch` - is an independent version of the repo. For example I work in `dev` branch and when everything is tested and ready, I merge it into the `main` branch for everybody to download.

`Merge` - when a developer merges together two branches. It could lead to 'Merge conflicts' when the same file was changed in both branches. The developer has to resolve the conflict by choosing which changes to keep.

`Discard` or `Revert changes` - return the files to their initial state from the last commit.

`Commit` - when a developer changes files in the repo and creates a new "checkpoint" with these changes.

`Push` - process of uploading the committed files to the remote server.

In different version control systems these terms could vary, for example in Plastic SCM `Commit+Push` is called `Check-in`.

## What to install first
First you need to download and install Git: https://git-scm.com/downloads
From now on you can unlock your inner hackerman and work in command line. 

Alternatively you can download a Git UI Client. For example `Github Desktop`: https://desktop.github.com/

## How to clone a repo
If you want to properly "install" repository on your computer, you need to clone it.
On Github.com go to the `"Code"` foldout and copy the link with .git in the end.

![image](https://github.com/stassius/StableHoudini/assets/35260274/a7be351f-4b52-430c-bcac-d22796ee7aff)


In Github Desktop go to File/Clone Repository, choose URL and paste the link. Don't forget to choose a proper installation folder and press `"Clone"`.

![image](https://github.com/stassius/StableHoudini/assets/35260274/40b62776-2e9f-4eb5-9b0a-911923635578)


This way you can install Stable Houdini or even Automatic1111. But to install A1111 extensions it's better to use the Extensions tab in Webui. Go to `Extensions/Available`, press `"Load from"` button, click `"Install"` next to a desired extension. After the installation is complete, go to `"Installed"` and press `"Apply and restart UI"`.

![image](https://github.com/stassius/StableHoudini/assets/35260274/32103715-074e-49fd-a9f3-48d6db1df26f)


## How to update
Select a repo in the list in Github Desktop. In the top bar you will see a button which would say `"Fetch origin"` or `"Pull origin"`.
`Fetch` means refresh. If `remote` has newer files it will be changed to `"Pull origin"`.

![image](https://github.com/stassius/StableHoudini/assets/35260274/4232d8e4-6eb6-4370-8296-f86151e2e860)

![image](https://github.com/stassius/StableHoudini/assets/35260274/dabd1392-7d5e-44b4-a9ca-6fd95b23b571)

You can press `"Pull origin"` to update your repo to the latest version.

But there is a caveat. As I said Git thinks that you're a developer. And if you have changed any files in the repo, it will assume that you want to commit them. So you will be unable to pull anything until you commit your files.

![image](https://github.com/stassius/StableHoudini/assets/35260274/0a838b9c-8608-4ff4-be1e-6d8d83a85c81)


When we're talking about Automatic1111 or Stable Houdini, you don't really want to commit anything. So if you have the changed files in the left panel, you have to Revert them to their initial state. 

If you want to save them you can copy them to another folder. When you're ready, right-click on a changed file (or you can select multiple files) and choose `Discard changes`. This will restore the initial state of these files from the last commit.

![image](https://github.com/stassius/StableHoudini/assets/35260274/d978336a-16e8-4507-a4ef-baab51ddd2bb)

After that you will be able to make Pull.

## How to update A1111 extensions
Every extension in A1111 has its own repository. It's more convenient to update them from Webui. Go to `Extensions/Installed` and click `"Check for updates"`. After that all the extensions will be pulled. 

![image](https://github.com/stassius/StableHoudini/assets/35260274/8bdcaad0-b8e2-4407-8011-c22a126a9368)

If the pull process had errors (for example caused by changed files, as we discussed earlier), you will see `"New commits"` or `"Behind HEAD"` in the `"Update"` column.  This means that this extension IS NOT UPDATED. 

![image](https://github.com/stassius/StableHoudini/assets/35260274/85f2c05a-c333-49f0-a7bd-f1d9b0e6d626)


You have to add the extension's repo to Github Desktop. Go to File/Add local repository, and choose the folder containing this extension in `webui/Extensions` folder.

![image](https://github.com/stassius/StableHoudini/assets/35260274/6db625cc-b8d4-4c12-8627-a2d913beb0d8)


After that the extension will appear in the list and you will be able to discard changes and pull the new version as described earlier.

![image](https://github.com/stassius/StableHoudini/assets/35260274/9dbe2c26-8059-4f97-b74e-a2d941ef56b3)

## Alternatives to Github Desktop
If you're on Windows, I'd suggest to install TortoiseGit: https://tortoisegit.org/ 
It's an extension for the system file explorer, so you don't have to add repository, just right click on the containing folder and choose `"Pull"` or `"Revert"` to discard changes

![image](https://github.com/stassius/StableHoudini/assets/35260274/7b0dcb0b-8176-499c-b413-b429c4b721ce)