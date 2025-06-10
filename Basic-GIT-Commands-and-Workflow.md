All information about commands can be found in [Git](https://github.com/git-guides)

When starting new task.
Always create branch from development branch. e.g. `develop/june`
>    git checkout -b eastly1997/developo_june_create_landing_page origin/develop/june

_note: kindly follow pattern $username/$branchname\_$task_<br>
**eastly1997/develop_june_create_landing_page** = your local branch<br>
**origin/develop/june** = remote branch<br>

Make pulling remote changes as your habit to keep your local repository updated. <br>
Specially after creating branch and before pushing your commit to remote.
>    git pull --rebase

To add all your changes in staging area, you can use the git add command<br>
**Remember to always save all files first. `File > Save All` or use shortcut `Ctrl + K, S`**
>    git add .

After adding all changes, you should add commit message. Kindly keep the template for consistency
[#Module] #Title
>    git commit -m "[LANDING] Update login page"

Finally, to push your commit to the remote repository
>    git push origin HEAD:develop/june

**develop/june = origin branch where you create your original branch**

