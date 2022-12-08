<hr noshade="noshade">
<center>
<a href="Home"> [Home]</a>
<a href="Planning"> [Planning]</a>
<a href="Testing,-buildbot-and-the-test-farm"> [Testing,buildbot and the test farm]</a>
<a href="Git"> [Git]</a>
</center>
<hr noshade="noshade">

THIS IS A TEST TO SEE HOW TO SINGLE OUT SOME PART OF STATEMENTS IN GITHUB+MARKDOWN. NONE OF THE USUAL WAYS TO GENERATE COLORS WORK WITH MARKDOWN+HTML WORK... 
For example `<span style="color: green"> OR <font color="green">` DO NOT WORK.


==highlight== Does not work

***bold and italics*** Works

'monospace' Does not work

^^underline me^^ Does not work

`Emphasized with back ticks` Works

`Emphasize and **bold** and *italics* inside` Does not work

**Bold and `emphasize` inside** Works

*Italics and `emphasize` inside* Works


# Access configuration

As an Abinit Developer, you might want to make it easier and more comfortable for you to access the relevant repositories and tune your access parameters whenever needed, without having to restart from scratch every time you change something. There are two software components you need to tweak in order to achieve this: SSH and Git.

Here, we will suppose that you have already configured your Gitlab account properly and added the relevant SSH public keys to your profile, and that you have opened a terminal.
Note that with Gitlab account we mean an account on our **internal server** at gitlab.abinit.org and not an account on the gitlab.com portal!

## Configuring SSH

To be able to push your contributions to the Abinit Forge efficiently, you need to add the following section to your *~/.ssh/config*. Just create the file if it does not exist.

	Host abinit-forge
	    HostName gitlab.abinit.org
	    User git
	    ServerAliveInterval 52
	    Compression yes

You will then be able to use the *abinit-forge* keyword with Git to clone, pull, and push, to your repository. Later, whenever you need to tune any SSH-related parameter, you will just have to edit *~/.ssh/config* and all your changes will be automatically and instantly available to Git, in all your working trees.

## Configuring Git for the first time

If this is the very first time you run Git and plan to contribute to Abinit, we urge you to set the following parameters before doing anything else, by typing the following:

	mkdir -p $HOME/.config/git
	git config --global user.name "Firstname Lastname"
	git config --global user.email "someone@someserver.somedomain"
	git config --global core.editor "my_preferred_editor"
	git config --global core.excludesFile "$HOME/.config/git/ignore"
	git config --global color.ui "auto"
	git config --global merge.conflictstyle "diff3"

where you replace *Firstname*, *Lastname*, *someone@someserver.somedomain*, and *my_preferred_editor*, by your respective first name, last name, email address, and preferred editor.

## Configuring Git for the Abinit Forge

Once you have configured SSH to access the Abinit Forge, if this is the only remote address you use, the only thing you have to do with Git is using the **abinit-forge** keyword when dealing with the Forge.

To clone your repository, just type the following:

	git clone abinit-forge:DEVELOPER/abinit

where you replace *DEVELOPER* by your Abinit Forge login.

If you had already cloned your repository before setting SSH and want to benefit from this new configuration, just go to the top directory of your Abinit working tree and type:

	git remote set-url origin abinit-forge:DEVELOPER/abinit


## Additional info: Setup of the SSH environment

In order to avoid typing your password every time you issue a command that accesses gitlab,
you have to introduce your public keys in your profile ( https://gitlab.abinit.org/profile/keys ).

On your local machine, generate a ssh key of **RSA type** only **WITHOUT passphrase** :

    ssh-keygen -t rsa
    
and call it **id_rsa_gitlab** .

Then add a section in the **~/.ssh/config** file :

	host gitlab
	  Hostname gitlab.abinit.org
	  User git
	  KeepAlive yes
	  IdentityFile ~/.ssh/id_rsa_gitlab

and then, copy the public key **id_rsa_gitlab.pub** on gitlab.

Now, you can use (on your local machine) the following syntax :

	git clone gitlab:user_id/abinit.git

instead of the above-mentioned

	git clone git@gitlab.abinit.org:user_id/abinit.git

To be sure the key is proposed each time git calls ssh, you can use ssh-agent:

    ssh-agent # this starts the agent, and provides the process id
    # execute the 3 lines of commands that ssh-agent proposes, e.g.
    SSH_AUTH_SOCK=/tmp/ssh-ngsERHER3K1HS/agent.15589; export SSH_AUTH_SOCK;
    SSH_AGENT_PID=15590; export SSH_AGENT_PID;
    echo Agent pid 15590;
    ssh add ~/.ssh/id_rsa_gitlab # add the corresponding ssh key for gitlab


## Configuring Git for Launchpad

If you are using and/or developing Abinit-related packages located on Launchpad, we recommend you to add the following to your Git configuration:

	git config --global "url.git+ssh://USER@git.launchpad.net/.insteadOf" "lp:"

where you replace **USER** by your Launchpad user name.

Once done, you can interact with Launchpad through the "lp:" prefix, e.g.:

	git clone lp:abinit-fallbacks

or:

	git clone lp:~abinit-fallbacks-developers/libpsml

***

# git(lab) : ABINIT specificities

## Standard names (projects, ID, branches)

Let us suppose that you are one of the ABINIT developers ...

Every "physical" developer of ABINIT using gitlab has his/her specific `user_id` (e.g. `gonze`).
Moreover, an additional "virtual" developer, called `trunk`, is also defined.

On the ABINIT gitlab server, an ABINIT project can be defined, specifically for you, with address 
 **git@gitlab.abinit.org:user_id/abinit.git**. In order to do this, log on https://gitlab.abinit.org, go to "Explore projects", find "Trunk / Abinit" (+perhaps select "All"), then click on the "Fork" button.  
You need to contact Jean-Michel Beuken to have access to the ABINIT gitlab.

In order to start to work locally (not on the ABINIT gitlab server, but on your own machine), you should setup the SSH environment for gitlab, as described  [in the last section of this document](#additional-info-setup-of-the-ssh-environment-1). In particular on some machines you need to have an ssh agent running with your rsa key already available, so that git finds it when it runs ssh.

You have by default a `master` branch and a `develop` branch in your repository, but can create or work on other branches, following the philosophy of git. In particular, according to  [gitflow](http://nvie.com/posts/a-successful-git-branching-model), this `master` branch will be of little use for the "physical" developers (including you), as we will see later, while the `develop` and `release-*` branches will be quite important for you.

The visibility level of the ABINIT projects of the `user_id` developers and of the `trunk` developer is "internal". The **`trunk`/abinit.git** (well, only the **master** branch) is however mirrored on github.

## (Quick start) Cloning from gitlab

In order to clone from the gitlab repository to your gitlab repository on your local machine (either for the first time, or in order to restart from a fresh copy of the gitlab repository), the recommended command is :  
	git clone gitlab:`user_id`/abinit.git -b develop  
where user_id is to be replaced by the adequate name.

[Additional explanation : the normal "clone" command from the gitlab repository to his/her gitlab repository on his/her local machine is :  
**git clone git@gitlab.abinit.org:user_id/abinit.git**  
However, with the proper SSH environment, the following "clone" command can be used :  
**git clone gitlab:user_id/abinit.git**  
This will clone the **master**, while the usual working branch is the **develop** branch, that can be obtained directly with the above-mentioned command.]

After some modifications, using the git commands (e.g. git add, git commit ...), you can push on the gitlab server thanks to :   
**git push**  
[ or  
**git push --tags**       ( **double-dash before tags** )  
if tags have been introduced...]  
In order for the modifications to be merged in the **trunk**, a merge request has to be issued, as described later.

The same might be done for other branches, created from the local **develop** one, using the commands :  
**git branch another_branch**  
**git checkout another_branch**  
For pushing, the first time, use :**  
**git push -u origin another_branch**.
 
You are able to create your own additional branches, either locally or on gitlab. The name is your own choice.


## Git branches

In the ABINIT+git workflow: 

*  By default, all branches pushed on gitlab might be tested on-demand by the user.

*  In order to be merged in the trunk, the branch has to be **on-track**, [as explained later](#what-is-an-on-track-branch-). You have to issue a "merge request" on gitlab (to the trunk virtual developer). 

*  Only branches that are **on-track** and that have succeeded (or passed) all the automatic tests are considered for merge (as was the case previously).

The **develop** branch in the ABINIT naming scheme corresponds to the development stage. The **release-*** branches in the ABINIT naming scheme  corresponds to release candidates or hotfix branches. It is slightly simpler than the gitflow naming scheme.

In the git philosophy, branches are often created, then merged, then destroyed. The ABINIT developer is encouraged to take advantage of this flexibility. However, many developers work only on one main project, and will already be satisfied by simply using their **develop** branch.


## How to trigger the action of buildbot ? (On-demand)

The developer has to use the *git on-demand form on the ABINIT buildbot portal ([https://bbportal.abinit.org](https://bbportal.abinit.org)). The authentification is made with login/password of gitlab.

One important feature has to be taken into account : with git, each commit is characterized by a SHA-1 code (40 hexadecimal characters). The four first characters actually define the commit with 1 combination out of 65536 4-character combinations, while the five first characters define the commit with 1 combination out of 1048576 5-character combinations.

Gitlab knows the repository of the different users, the existing branches, as well as the SHA-1 code of each commit. The three following fields must be defined by the developer for buildbot to know which is the revision of ABINIT to be run:
 1.  “User” : choose one of the existing User_ID from the menu. Default value : **user_id** .
 2.  “Branch” : choose one of the existing User_ID from the menu. Default value : **develop**.
 3.  “Commit” : the developer can enter a free text with the first hexadecimal characters of the SHA-1 code of the commit (in case different commits of the user on the branch have the same first characters, the last commit will be taken by buildbot). Default value : the last commit of User/Branch.


## What is an "on-track" branch ?

For a **develop** branch to be **on-track**, a specific commit must be contained in the past history of the branch. This specific commit will be tagged in the **trunk/develop** branch (actually, corresponding to the definition of the start of the version).

For a **release-*** branch to be **on-track**, not only a specific commit must be contained in the past history of the branch, but also the commit that starts the next development version **cannot** be present. Only one among the **release-*** branches is **on-track** at any time.

As an example, suppose we were on ABINIT v9.0.0, and want to start preparing a release 9.0.1 (for release) and a new v9.1.0 (for development)   :

*  a branch entitled **release-9.0** will be forked from the **develop** branch ;

*  after this branching, the first commit in the **release-9.0** branch will be tagged start-9.0, while the first commit in the develop is the commit d51ce822

*  for a **develop** branch to be considered **on-track** (and eligible for a merge request), the commit d51ce822 must be present ;

*  for a **release-9.0** branch to be considered **on-track** (and eligible for a merge request), the commit tagged start-9.0 must be present, while it will be forbidden to contain the commit d51ce822 .

In complement to the start of a X.Y.Z version being tagged as "start-X.Y.Z",
the commit that ends some X.Y.Z version of ABINIT will be tagged "X.Y.Z".


## What is shown in the Buildbot Status table ?

(See the Buildbot Status at https://bbportal.abinit.org/#/status)

The Buildbot Status table show a summary of the recent results obtained by the test farm for active branches.
If you want to see all the results, select the "filters" : all + all , then click on the update button.
The default selection of bots, that is the "night" set, should be adequate for all merge requests.
The selection capabilities of the Buildbot Status table are rather extended, you have to play a bit wit them.

## How and when will the merge in the master branch be done ?

In order for your development to be incorporated, there should be a gitlab “merge request” from your specific **user_id** to the **trunk**. 
For most branches of **user_id**, the merge request will be to the **trunk/develop** branch. 
(See the list of merge requests at https://bbportal.abinit.org/#/mr)

However, when a **release-*** branch is ready to be merged, the "merge request" should target the corresponding **trunk/release-*** branch. 

The master branch is only used by the **trunk**. So, never issue a merge request to **trunk/master**.

You are supposed to merge, inside your branches, specific tagged branches from the **trunk** user, in order to avoid divergences. These specific tagged branches will be advertised. As [mentioned earlier](#what-is-an-on-track-branch-), the presence of such tagged commits allows one to identify whether the branch is **on-track**, before an automatic testing to be done.

## How to synchronize with the "trunk" virtual user ?

In order to keep your branches **user_id/develop** or **user_id/release-*** up to date with those of the **trunk** virtual user, you should first define git@gitlab.abinit.org:trunk/abinit.git as a remote :

	git remote add trunk gitlab:trunk/abinit.git

Then, in order to synchronize, in a first step, issue :

	git fetch trunk

then, if the **develop** branch is to be updated, supposing it is checked out, merge the **trunk/develop** in your **develop** : 

	git merge remotes/trunk/develop

You can combine the last two commands in one as:

	git pull trunk develop

## How to set up a "hotfix" branch to be merged in trunk/release-x.y ?

If you have a hotfix, a new branch has to be created. To fix the ideas, let's suppose you want to communicate a bug fix to ABINITv9.8, you have to issue :

	git branch release-9.8 start-9.8.0    (this creates the branch release-9.8 from the start-9.8.0 tag)
	git checkout release-9.8
	git merge remotes/trunk/release-9.8
	git push -u origin release-9.8

That's it ! You can now make modifications in your **release-9.8**, then issue a merge request to the **trunk/release-9.8** .

## Additional info: how to not mess with your branches ? ... show-branch ...

To see which branches are present in your current copy of abinit type:

	git show-branch -a 

(documented at [https://git-scm.com/docs/git-show-branch](https///git-scm.com/docs/git-show-branch)).
This should also list the remotes (if not add -r). An example output:
	

	* [develop] Merge branch 'develop' of gitlab:trunk/abinit into develop
	 ! [master] Minor modif, to initialize v8.7.3 modified:   KNOWN_PROBLEMS
	  ! [origin/HEAD] Minor modif, to initialize v8.7.3 modified:   KNOWN_PROBLEMS
	   ! [origin/develop] Merge branch 'develop' of gitlab:trunk/abinit into develop
	    ! [origin/master] Minor modif, to initialize v8.7.3 modified:   KNOWN_PROBLEMS
	     ! [trunk/develop] Import inside gitlab develop, the modifications from v8.6.2 to v8.6.3 
	      ! [trunk/master] Minor modif, to initialize v8.7.3 modified:   KNOWN_PROBLEMS


The syntax is compact but a bit barbaric: the first section gives you the branches which are actually present, with a star for the one currently checked out. The other branches are offset by 1 space.

	
	-  -    [develop] Merge branch 'develop' of gitlab:trunk/abinit into develop

	*  + +  [trunk/develop] Import inside gitlab develop, the modifications from v8.6.2 to v8.6.3 

The second section shows commits, and can tell you the relation between the branches. Commits are marked with a + in each column for each branch they are included in, and merges with a -. Note that the master branches are never used, the top commit is a merge of trunk into the current develop, and the second commit is contained in the currently active, the origin/develop (of which it is just a clone), and the trunk/develop branches.

## Additional info: Setup of the SSH environment

In order to avoid typing your password every time you issue a command that accesses gitlab,
you have to introduce your public keys in your profile ( https://gitlab.abinit.org/profile/keys ).

On your local machine, generate a ssh key of **RSA type** only **WITHOUT passphrase** :

    ssh-keygen -t rsa
    
and call it **id_rsa_gitlab** .

Then add a section in the  **~/.ssh/config** file :

	host gitlab
	  Hostname gitlab.abinit.org
	  User git
	  KeepAlive yes
	  IdentityFile ~/.ssh/id_rsa_gitlab
   
and then, copy the public key **id_rsa_gitlab.pub** on gitlab.

Now, you can use (on your local machine) the following syntax :

	git clone gitlab:user_id/abinit.git

instead of the above-mentioned

	git clone git@gitlab.abinit.org:user_id/abinit.git

To be sure the key is proposed each time git calls ssh, you can use ssh-agent:

    ssh-agent # this starts the agent, and provides the process id
    # execute the 3 lines of commands that ssh-agent proposes, e.g.
    SSH_AUTH_SOCK=/tmp/ssh-ngsERHER3K1HS/agent.15589; export SSH_AUTH_SOCK;
    SSH_AGENT_PID=15590; export SSH_AGENT_PID;
    echo Agent pid 15590;
    ssh add ~/.ssh/id_rsa_gitlab # add the corresponding ssh key for gitlab

<!--For further details, please consult the official documentation https://gitlab.abinit.org/help/ssh/README.md-->
