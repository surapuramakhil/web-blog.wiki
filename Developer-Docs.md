this doc is all about how to set-up local development environment
(Especially for Beginners who are new to development and open source)

***


### Get started

to setup git local   -  [git local setup Tutorial](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

* you can use any JS supported ide preference you like but I would strongly recommend using IntelliJ Idea IDE  community edition/web storm (free for students). 


***

If you are working in your forked repo, before submitting a pull request (PR) make sure your master is up to date with current master.
** To do this you need to sync your forked repo with actual one 
here is the [Tutorial / Docs](https://help.github.com/articles/syncing-a-fork/)


### Things to be set to make development easy 
* when you guys create a new branch do remember to set upstream of the branch to itself.
To create a new branch
> git branch \<branchName\>

 * to set upstream 

> git push/branch --set-upstream origin \<branchName\>

we use push if your branch doesn't exist in remote repo and branch if your branch exists.

Do read setup docs page in wiki

