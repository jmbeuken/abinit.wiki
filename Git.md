# Access configuration

As an Abinit Developer, you might want to make it easier and more comfortable for you to access the relevant repositories and tune your access parameters whenever needed, without having to restart from scratch every time you change something. There are two software components you need to tweak in order to achieve this: SSH and Git.

Here, we will suppose that you have already configured your Gitlab account properly and added the relevant SSH public keys to your profile, and that you have opened a terminal.
Note that with Gitlab account we mean an account on our **internal server** at gitlab.abinit.org and not an account on the gitlab.com portal!
## Configuring SSH

To be able to push your contributions to the Abinit Forge efficiently, you need to add the following section to your *%%~%%/.ssh/config*. Just create the file if it does not exist.

	:::ssh
	Host abinit-forge
	    HostName gitlab.abinit.org
	    User git
	    ServerAliveInterval 52
	    Compression yes


You will then be able to use the *abinit-forge* keyword with Git to clone, pull, and push, to your repository. Later, whenever you need to tune any SSH-related parameter, you will just have to edit *%%~%%/.ssh/config* and all your changes will be automatically and instantly available to Git, in all your working trees.

## Configuring Git for the first time

If this is the very first time you run Git and plan to contribute to Abinit, we urge you to set the following parameters before doing anything else, by typing the following:

	:::sh
	mkdir -p $HOME/.config/git
	git config --global user.name "Firstname Lastname"
	git config --global user.email "someone@someserver.somedomain"
	git config --global core.editor "my_preferred_editor"
	git config --global core.excludesFile "$HOME/.config/git/ignore"
	git config --global color.ui "auto"
	git config --global merge.conflictstyle "diff3"

where you replace *Firstname*, *Lastname*, *someone@someserver.somedomain*, and *my_preferred_editor*, by your respective first name, last name, email address, and preferred editor.

## Configuring Git for the Abinit Forge

Once you have configured SSH to access the Abinit Forge, if this is the only remote address you use, the only thing you have to do with Git is using the *abinit-forge* keyword when dealing with the Forge.

To clone your repository, just type the following:
`git clone abinit-forge:DEVELOPER/abinit`{sh}
where you replace *DEVELOPER* by your Abinit Forge login.

If you had already cloned your repository before setting SSH and want to benefit from this new configuration, just go to the top directory of your Abinit working tree and type:
`git remote set-url origin abinit-forge:DEVELOPER/abinit`


## Additional info: Setup of the SSH environment

In order to avoid typing your password every time you issue a command that accesses gitlab,
you have to introduce your public keys in your profile ( https://gitlab.abinit.org/profile/keys ).

On your local machine, generate a ssh key of `<color red>`RSA`</color>` type only `<color red>`WITHOUT passphrase`</color>` :

    ssh-keygen -t rsa
    
and call it *id_rsa_gitlab* .

Then add a section in the  ~/.ssh/config file :

    host gitlab
   Hostname gitlab.abinit.org
   User git
   KeepAlive yes
   IdentityFile ~/.ssh/id_rsa_gitlab
   
   

and then, copy the public key *id_rsa_gitlab.pub* on gitlab.

Now, you can use (on your local machine) the following syntax :\\
`<color blue>`git clone gitlab:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>` \\   
instead of the above-mentioned\\
`<color blue>`git clone git@gitlab.abinit.org:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>`

To be sure the key is proposed each time git calls ssh, you can use ssh-agent:

    ssh-agent # this starts the agent, and provides the process id
    # execute the 3 lines of commands that ssh-agent proposes, e.g.
    SSH_AUTH_SOCK=/tmp/ssh-ngsERHER3K1HS/agent.15589; export SSH_AUTH_SOCK;
    SSH_AGENT_PID=15590; export SSH_AGENT_PID;
    echo Agent pid 15590;
    ssh add ~/.ssh/id_rsa_gitlab # add the corresponding ssh key for gitlab


## Configuring Git for Launchpad

If you are using and/or developing Abinit-related packages located on Launchpad, we recommend you to add the following to your Git configuration:

	:::sh
	git config --global "url.git+ssh://USER@git.launchpad.net/.insteadOf" "lp:"

where you replace *USER* by your Launchpad user name.

Once done, you can interact with Launchpad through the "lp:" prefix, e.g.:
`git clone lp:abinit-fallbacks`{sh}
or:
`git clone lp:~abinit-fallbacks-developers/libpsml`{sh}


# git(lab) : ABINIT specificities

## Standard names (projects, ID, branches)

Let us suppose that you are one of the ABINIT developers ...

Every "physical" developer of ABINIT using gitlab has his/her specific `<color red>`user_id`</color>` (e.g. `<color red>`gonze`</color>`).
Moreover, an additional "virtual" developer, called `<color red>`trunk`</color>`, is also defined.

On the ABINIT gitlab server, an ABINIT project can be defined, specifically for you, with address `<color blue>`git@gitlab.abinit.org`</color>`:`<color red>`user_id`</color>``<color blue>`/abinit.git`</color>`. In order to do this, log on https://gitlab.abinit.org, go to "Explore projects", find "Trunk / Abinit" (+perhaps select "All"), then click on the "Fork" button. You need to contact Jean-Michel Beuken to have access to the ABINIT gitlab.

In order to start to work locally (not on the ABINIT gitlab server, but on your own machine), you should setup the SSH environment for gitlab, as described  [in the last section of this document](developers/git/specificities_git_abinit#Additional_infosetup_of_the_ssh_environment). In particular on some machines you need to have an ssh agent running with your rsa key already available, so that git finds it when it runs ssh.

You have by default a `<color magenta>`master`</color>` branch and a `<color magenta>`develop`</color>` branch in your repository, but can create or work on other branches, following the philosophy of git. In particular, according to  [gitflow](http://nvie.com/posts/a-successful-git-branching-model), this `<color magenta>`master`</color>` branch will be of little use for the "physical" developers (including you), as we will see later, while the `<color magenta>`develop`</color>` and `<color magenta>`release-`</color>` branches will be quite important for you.


The visibility level of the ABINIT projects of the `<color red>`user_id`</color>` developers and of the `<color red>`trunk`</color>` developer is "internal". The `<color red>`trunk`</color>``<color blue>`/abinit.git`</color>` (well, only the `<color magenta>`master`</color>` branch) is however mirrored on github.
## (Quick start) Cloning from gitlab

In order to clone from the gitlab repository to your gitlab repository on your local machine (either for the first time, or in order to restart from a fresh copy of the gitlab repository), the recommended command is : \\
`<color blue>`git clone gitlab:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>` -b `<color magenta>`develop`</color>`\\
where `<color red>`user_id`</color>` is to be replaced by the adequate name.\\
\\
[Additional explanation : the normal "clone" command from the gitlab repository to his/her gitlab repository on his/her local machine is : \\
`<color blue>`git clone git@gitlab.abinit.org:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>` \\
However, with the proper SSH environment, the following "clone" command can be used : \\
`<color blue>`git clone gitlab:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>` \\
This will clone the `<color magenta>`master`</color>`, while the usual working branch is the
`<color magenta>`develop`</color>` branch, that can be obtained directly with the above-mentioned command.]\\
\\
After some modifications, using the git commands (e.g. git add, git commit ...), you can push on the gitlab server thanks to : \\
`<color blue>`git push `</color>`\\
[ or\\
`<color blue>`git push --tags  `</color>`     `<color red>`( double-dash before tags )`</color>`\\
if tags have been introduced...]\\
In order for the modifications to be merged in the trunk, a merge request has to be issued, as described later.\\
\\
The same might be done for other branches, created from the local `<color magenta>`develop`</color>` one, using the commands : \\ 
`<color blue>`git branch `</color>``<color magenta>`another_branch`</color>` \\
`<color blue>`git checkout `</color>``<color magenta>`another_branch`</color>` \\
For pushing, the first time, use : \\
 `<color blue>`git push -u origin`</color>` `<color magenta>`another_branch`</color>`.\\
You are able to create your own additional branches, either locally or on gitlab. The name is your own choice.


## Git branches

`<color brown>`In the ABINIT+git workflow`</color>`: 

*  By default, all branches pushed on gitlab might be tested on-demand by the user.

*  In order to be merged in the trunk, the branch has to be **on-track**, [as explained later](developers/git/specificities_git_abinit#what_is_an_on-track_branch). You have to issue a "merge request" on gitlab (to the `<color red>`trunk`</color>` virtual developer). 

*  Only branches that are **on-track** and that have succeeded (or passed) all the automatic tests are considered for merge (as was the case previously).

The `<color magenta>`develop`</color>` branch in the ABINIT naming scheme corresponds to the development stage. The `<color magenta>`release-`</color>` branches in the ABINIT naming scheme  corresponds to release candidates or hotfix branches. It is slightly simpler than the gitflow naming scheme.

In the git philosophy, branches are often created, then merged, then destroyed. The ABINIT developer is encouraged to take advantage of this flexibility. However, many developers work only on one main project, and will already be satisfied by simply using their `<color magenta>`develop`</color>` branch.


## How to trigger the action of buildbot ? (On-demand)

The developer has to use the *git on-demand form on the ABINIT buildbot portal ([https:*bbportal.abinit.org](https///bbportal.abinit.org))//. The authentification is made with login/password of gitlab.

One important feature has to be taken into account : with git, each commit is characterized by a SHA-1 code (40 hexadecimal characters). The four first characters actually define the commit with 1 combination out of 65536 4-character combinations, while the five first characters define the commit with 1 combination out of 1048576 5-character combinations.

Gitlab knows the repository of the different users, the existing branches, as well as the SHA-1 code of each commit. The three following fields must be defined by the developer for buildbot to know which is the revision of ABINIT to be run:
 1.  “User” : choose one of the existing User_ID from the menu. Default value : `<color red>`user_id`</color>` .
 2.  “Branch” : choose one of the existing User_ID from the menu. Default value : `<color magenta>`develop`</color>`.
 3.  “Commit” : the developer can enter a free text with the first hexadecimal characters of the SHA-1 code of the commit (in case different commits of the user on the branch have the same first characters, the last commit will be taken by buildbot). Default value : the last commit of User/Branch.


## What is an "on-track" branch ?

For a `<color magenta>`develop`</color>` branch to be **on-track**, a specific commit must be contained in the past history of the branch. This specific commit will be tagged in the `<color red>`trunk`</color>`/`<color magenta>`develop`</color>` branch (actually, corresponding to the definition of the start of the version).

For a `<color magenta>`release-`</color>` branch to be **on-track**, not only a specific commit must be contained in the past history of the branch, but also the commit that starts the next development version **cannot** be present. Only one among the `<color magenta>`release-`</color>` branches is **on-track** at any time.

As an example, suppose we were on ABINIT v9.0.0, and want to start preparing a release 9.0.1 (for release) and a new v9.1.0 (for development)   :

*  a branch entitled `<color magenta>`release-9.0`</color>` will be forked from the `<color magenta>`develop`</color>` branch ;

*  after this branching, the first commit in the `<color magenta>`release-9.0`</color>` branch will be tagged start-9.0, while the first commit in the `<color magenta>`develop`</color>` is the commit d51ce822

*  for a `<color magenta>`develop`</color>` branch to be considered **on-track** (and eligible for a merge request), the commit d51ce822 must be present ;

*  for a `<color magenta>`release-9.0`</color>` branch to be considered **on-track** (and eligible for a merge request), the commit tagged start-9.0 must be present, while it will be forbidden to contain the commit d51ce822 .

In complement to the start of a X.Y.Z version being tagged as "start-X.Y.Z",
the commit that ends some X.Y.Z version of ABINIT will be tagged "X.Y.Z".





## What is shown in the Buildbot Status table ?

(See the Buildbot Status at https://bbportal.abinit.org/#/status)

The Buildbot Status table show a summary of the recent results obtained by the test farm for active branches.
If you want to see all the results, select the "filters" : all + all , then click on the update button.
The default selection of bots, that is the "night" set, should be adequate for all merge requests.
The selection capabilities of the Buildbot Status table are rather extended, you have to play a bit wit them.

## How and when will the merge in the master branch be done ?

In order for your development to be incorporated, there should be a gitlab “merge request” from your specific `<color red>`user_id`</color>` to the `<color red>`trunk`</color>`. 
For most branches of `<color red>`user_id`</color>`, the merge request will be to the `<color red>`trunk`</color>`/`<color magenta>`develop`</color>` branch. 
(See the list of merge requests at https://bbportal.abinit.org/#/mr)

However, when a `<color magenta>`release-`</color>` branch is ready to be merged, the "merge request" should target the corresponding `<color red>`trunk`</color>`/`<color magenta>`release-`</color>` branch. 

The master branch is only used by the trunk. So, never issue a merge request to trunk/master.

You are supposed to merge, inside your branches, specific tagged branches from the `<color red>`trunk`</color>` user, in order to avoid divergences. These specific tagged branches will be advertised. As [mentioned earlier](developers/git/specificities_git_abinit#what_is_an_on-track_branch), the presence of such tagged commits allows one to identify whether the branch is **on-track**, before an automatic testing to be done.

## How to synchronize with the "trunk" virtual user ?

In order to keep your branches `<color red>`user_id`</color>`/`<color magenta>`develop`</color>` or 
`<color red>`user_id`</color>`/`<color magenta>`release-`</color>` up to date with those of the `<color red>`trunk`</color>` virtual user, you should first define git@gitlab.abinit.org:trunk/abinit.git as a remote :

   git remote add trunk gitlab:trunk/abinit.git

Then, in order to synchronize, in a first step, issue :

   git fetch trunk

then, if the develop branch is to be updated, supposing it is checked out, merge the trunk/develop in your develop : 

   git merge remotes/trunk/develop

You can combine the last two commands in one as:

   git pull trunk develop

## How to set up a "hotfix" branch to be merged in trunk/release-x.y ?

If you have a hotfix, a new branch has to be created. To fix the ideas, let's suppose you want to communicate a bug fix to ABINITv9.8, you have to issue :

   git branch release-9.8 start-9.8.0    (this creates the branch release-9.8 from the start-9.8.0 tag)
   git checkout release-9.8
   git merge remotes/trunk/release-9.8
   git push -u origin release-9.8

That's it ! You can now make modifications in your release-9.8, then issue a merge request to the trunk/release-9.8 .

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

On your local machine, generate a ssh key of `<color red>`RSA`</color>` type only `<color red>`WITHOUT passphrase`</color>` :

    ssh-keygen -t rsa
    
and call it *id_rsa_gitlab* .

Then add a section in the  ~/.ssh/config file :

    host gitlab
   Hostname gitlab.abinit.org
   User git
   KeepAlive yes
   IdentityFile ~/.ssh/id_rsa_gitlab
   

and then, copy the public key *id_rsa_gitlab.pub* on gitlab.

Now, you can use (on your local machine) the following syntax :\\
`<color blue>`git clone gitlab:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>` \\   
instead of the above-mentioned\\
`<color blue>`git clone git@gitlab.abinit.org:`</color>``<color red>`user_id`</color>``<color blue>`/abinit.git`</color>`

To be sure the key is proposed each time git calls ssh, you can use ssh-agent:

    ssh-agent # this starts the agent, and provides the process id
    # execute the 3 lines of commands that ssh-agent proposes, e.g.
    SSH_AUTH_SOCK=/tmp/ssh-ngsERHER3K1HS/agent.15589; export SSH_AUTH_SOCK;
    SSH_AGENT_PID=15590; export SSH_AGENT_PID;
    echo Agent pid 15590;
    ssh add ~/.ssh/id_rsa_gitlab # add the corresponding ssh key for gitlab

For further details, please consult the official documentation `<https://gitlab.abinit.org/help/ssh/README.md>`
