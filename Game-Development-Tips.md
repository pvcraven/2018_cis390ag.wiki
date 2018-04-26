## Project Selection Tips

## Self-Promotion

## Unity Tips

## Project Management Tips

## Tips To Be A Good Team Member

## Tips To Avoid Wasting Work

## Tips When You Don't Know What To Contribute

## Code Architecture Tips

## Coding Tips

## Ways To Avoid Regression

## Git Tips

### Git Commands

* `git status` - See what has changed
* `git fetch` - Grab stuff from the server, but don't merge
* `git merge` - Merge 
* `git merge --no-commit --no-ff test_branch` - Merge, but don't commit the merge
* `git merge --abort` - Abort a merge
* `git pull` - Fetch and Merge
* `git add myfile.txt` - Add `myfile.txt` to be committed
* `git add .` - Add everything
* `grep -r "<< HEAD" *` - Search all files to see if there is merge error text. Do this before committing
* `git checkout --ours "myfile.txt"` - Toss your changes in a merge, use theirs
* `git checkout --theirs "myfile.txt"` - Toss their changes, use yours
* `git checkout -- .` - Remove all your changes, go back to what was last committed. Untracked files are kept.
* `git -f clean` - Remove untracked files
* `git checkout 44fd` - Find the hash of a check-in, and you can go back to that check in. (Don't use 44fd, but replace with the has you want.)
* `git checkout master` - Go back to most recent check in on the master branch.
* `git commit -m "My message"` - Commit your work. Use a descriptive message or the other people in the class will be irritated with you.
* `git push` - Push commit up to the server.
