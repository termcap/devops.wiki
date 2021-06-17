* git branch <- list the branches 
* git cat-file -p {hashvalue of commit/object} <- Gives you more information of the commit or object etc.
* git config --global color.ui auto <- colorize the git output.
* git checkout/switch {branch name} <- Change the branch.
* git merge {branch-name} <- merge the branch named in the command with the current working branch.
* git branch -m {"new name"} <- rename the branch, an empty branch will require a first commit before doing this.
* git tag v_stab_01 <- tag the latest commit with the tag v_stab_01
* git tag <- show all tags
* git show-ref main <- shows the commit on local and remote branch, here they are different, so either a push or pull is needed
> * $ git show-ref main
> * 0583ef98b7baa0783e3f4b316fb20aa10ec3494f refs/heads/main
> * 01fb39ef00f86b3010f4f82fda52386344d7b991 refs/remotes/origin/main
* post push 
> * $ git show-ref main
> * 0583ef98b7baa0783e3f4b316fb20aa10ec3494f refs/heads/main
> * 0583ef98b7baa0783e3f4b316fb20aa10ec3494f refs/remotes/origin/main


