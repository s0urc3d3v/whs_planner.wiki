# Commiting
* Commit your changes every time you make a significant change and before you stop working.  These commit are local and will not be avaible on github
until you push them (see section 2)
* To commit in intellij select VCS -> Git -> Commit or cmd+k

# Pushing
* Pushing copies all your local commits to the server so they are available on the remote git repo.
* Any commits you make should be pushed eventually so a good habit would be to push before you stop working.  WARNING: this code is now in current
in the branch you pushed to so **don't** push unless you have code that runs without error.
* To push in intellij select 'VCS' -> Git -> Push or shift+cmd+k

# Pushing
* Pull before you start working to make sure you have the most up to date version of the code.
* Pulling will also update branch changes and anything else that happens on the remote end
* To pull in intellij select 'VCS' -> Git -> Pull

# Merging
* If you have implemented a significant change to the project that is in a stable state it should be merged into the stable branch (currently packages).

## Steps to merge correctly
1. Checkout the branch you wish to merge **into** by going to 'VCS' -> 'Git' -> 'Branches' in intellij then selecting the branch you wish to merge into.  At this point you should select 'checkout'
2. Go to 'VCS' -> 'Git' -> 'Branches' in intellij and select the branch you where working on.  Next select 'merge'
3. Push (this will apply your changes to the remote branch'

# Adding Files
If you add a file wheather it is code or required for your code (drivers, layout files, etc) you should right click the file in intellij and go to 'Git' -> 'Add File' and commit.  Push to update the remote repo.

# Branching
Work **should not** be done on the stable branch.  Instead you should make a new branch for your development and eventual testing of your new code.  Once the code is working fully it can be merged into the master branch.  

## Making a Branch
1. Go to the [Github Repo Page](https://github.com/s0urc3d3v3l0pm3nt/whs_planner) and select the stable branch (currently packages) from the 'branches' dropdown.  Next go to the text field in the 'branches' dropdown and type the name of your new branch [team name]-[goal] (IE: Core-JsonSuport).
2. Open intellij and pull.
3. In intellij select "VCS" -> "Git" -> "branches" and select your new branch from under "remote" and then select checkout.
4. You are now ready to code.

# conflicts
* Conflicts occur when files exist in two places (2 branches being merged, remote and local files) that contain differences that can not coexist.  

## What to do in the event of a conflict
1. If you know that you want the version you have locally then accept that code
2. If you want parts of each select 'merger' and resolve the conflicts manually (note: You must resolve ALL differences before applying)

# What to push

## Push
* New code files
* Files that your code depends on (as long as they do not appear in the 'Don't push' section)
* Additional software for your code to run (drivers, layout files, etc) with any nesasary licenses associated with it

## Don't Push
* **Your .iml**
* Any file that contains sensitive data (passwords, usernames, client_ids, API keys, etc)