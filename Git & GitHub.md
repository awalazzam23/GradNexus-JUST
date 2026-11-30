
# Git
>_ `git` { get Git commands }
>_ `git `+(`--version`/`-v`)
>_ `git config --list`+[` --show-origin`{show configuration file}]
>_ `git config `+`__.__`
>_ `git config `+(3:`--system`/`--global`/`--local`)+[1:` --unset-all`]+` __.__`+[2:` "some_new_value"`]
:- 1 or 2, not both; 3: configuration files
>> >_ e.g `git config --global user.name "some_user_name"`
>> >_ e.g `git config --global user.email "some_email@example.com"`
:- -- remember to distinguish between Git account and GitHub account, they may be different
>> >_ Control Panel > User Accounts > Credential Manager > Windows Credentials > ...
>> >_ ... git:https://github.com > Edit / Remove { for changing GitHub account }
>_ `git init`+[` "some_name"`]
:- make current dir repo / project, or create new one with name
>_ `git status`
:- about branches, file changes and committing info
>_ `touch some_file.ext`
:? create and observe or one of them, or none, not sure
>_ `git mv some_old_name.ext some_new_name.ext` { rename file }
>_ `git add `+(`some_file.ext `-s)/`.`/(`-A`/`--all`:?)/`-u`
:- `.`: new & modified; (`-A`/`--all`:?): new & modified & deleted; `-u`: modified & deleted
:- choose for one commit; `.` means all
>_ `git rm `+[`--cached `]+`some_file.ext`
:- untrack file / remove file from repo, and mark it for deletion (stage deletion) for the next commit
:- `--cached`: delete file entirely (from working dir) if exists (not deleted manually)
>_ `git reset `+[`HEAD `{default, no difference}]+`some_file.ext` { unstage file (old) }
>_ `git restore --staged some_file.ext` { unstage file (new) }
>_ `git restore some_file.ext`
:- copy file from staging area (or `HEAD` commit if file isn't staged) to working dir (discard changes)
>_ `git commit `+[`--amend `]+(`-m`/`-am`:!)+` "some_message"` { commit set of changes }
:- `--amend`: change message of most resent commit, only if not pushed to remote repo yet
>_ `git log`+[` --oneline`/` --all`{and other branches}] { commit history of branch }
>_ `git reflog`
:- history of where local `HEAD` has been
>_ `git `+(`checkout `/`switch `)+(commit_hash)/`some_branch_name`
>_ `git checkout -b some_branch_name` { create and switch to new branch }
>_ `git checkout `+[(commit_hash)/`--`]+` some_file.ext` { restore file (old) }
:- (commit_hash): from specific commit; `--`: after is file or dir, not branch or commit
>_ `git revert `+(commit_hash) { undo changes in a previous commit as a new commit }
:- then type `:qa!`/`:qa` (?) and press (Enter) to save the new commit with default message
>_ `git revert `+[`--no-commit `]+(commit_hash){range begin}+`..`+((commit_hash)/`HEAD`){range end}
:- revert range of commits as new commits (from end to begin)
:- `--no-commit `: all in one commit
>_ `git revert --continue`
:- continue reverting after finishing resolving conflicts and staging chosen changes
>_ `git revert `+(`--skip`/`--abort`)
:- in a special sequencer state, entered when conflicts arise while reverting multiple commits
:- `--skip`: skip current conflicting commit and proceed to next one (changes won't be reverted)
:- `--abort`: completely cancel entire multi-commit revert operation
>_ `git reset --hard `+(commit_hash)
:- change current branch to specified commit, changing history, and deleting commits after last common commit
>_ `git branch`+[` -a`:!] { list branches }
>_ `git branch some_name`
:- create new branch (copy)
:? copy of main/master, recent commit, or current (with changes not saved yet)
>_ `git branch `+(`-m`/`-M`:?)+` some_old_branch_name some_new_branch_name` { rename branch }
>_ `git branch `+(`-m`/`-M`:?)+` some_new_branch_name` { rename current branch }
>_ `git branch `+(`-d`/`-D`{? force})+` some_name` { delete local branch }
>_ `git merge some_feature_branch_name some_main_branch_name` { merge feature branch into main branch }
>_ `git merge some_feature_branch_name` { merge a branch into current branch }
>_ `git rebase some_feature_branch_name`
:- add all commits upon existing ones, instead of `merge`, for personal use and clean history

# GitHub
>_ `git remote -v`
:- remote connections for local repo; if outputs nothing, so no connection
>_ `git remote` { list remote branches/origins }
>_ `git remote add `+(`origin `/`some_name `)+(link_of_repo_in_GitHub)/(repo_url)
>_ `git remote set-url `+"`origin `"+(repo_url) { change url of origin }
>_ `git push `+[`-u `]+"`origin`"+` some_local_branch_name` { upload local to remote }
:- `some_local_branch_name` was `some_remote_branch_name` in this summarization ?!
:- if local same as remote, goes to same branch, if different, then new remote branch
>_ `git pull `+"`origin`"+` some_remote_branch_name` { retrieve remote with merge }
:- always pull before push, to check conflicts
>_ `git fetch `+"`origin`" { retrieve remote without merge }
>_ `git clone `+(repo_url) { local copy of remote repo }
>_ `git branch --track `+(some_local_feature_branch)+` `+(origin/some_remote_feature_branch) { manual tracking }
>_ `git branch -vv` { check tracked branches }
>_ `git push `+"`origin`"+` --delete some_branch_name` { delete remote branch }
:? is auto-tracking clone
:! origin is name for primary remote repo

# Advanced
>? `git rebase -i HEAD~`+(number_of_previous_commits_to_pick)
>_ `git rebase -i `+(commit_before_problematic_ones) { I think this is same as previous :?}
>_ `git stash`
:- temp save uncommitted changes to work on something else without losing progress
>_ `git stash list` { list stashed changes }
>_ `git stash apply` { apply stashed changes }
>_ `git clean`+[` -n`{dry run, see what to delete}/` -f`{delete unflagged files}]
:- permanently delete untracked files and dirs
>_ `git tag v`+(version, like `1.2.3`) { tag release or milestone commits }
>_ `git push `+(origin:?)+` v`+(version, like `1.2.3`) { push tag to GitHub }
>_ `git push origin --tags` { push all tags }
>_ `git tag` { list tags }
>_ `git tag -d v`+(version, like `1.2.3`) { delete tag }
>_ `git cherry-pick `+(commit_hash_of_other_branch)
:- apply commit from branch to current, without merge all
>_ `git rm -rf --cashed .`
:- remove cashed ".gitignore" before adding, committing, and pushing its updates
