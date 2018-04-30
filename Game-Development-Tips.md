## Project Selection Tips
* Think small. The first game you make will be bad. Don't add too much fluff.
* Consider the horrors of 2D...

## Self-Promotion
* Reports are critical. Failing to turn in a report kills the grade.
* Status reports, even if they are just kept for you, will be key for promotion and tracking the work that you've done. Don't forget  to advertise the work that you are able to do. 

## Unity Tips
* Don't update Unity without checking with the class first - everyone should be using the same version to avoid any potential update changes.  
* **Always check in the meta file if you created the file**
* Add files in Unity not in the file explorer, then the .meta files will get added in the project

## Project Management Tips
* Establish critical tasks that need to be done from the first sprint on. 
* Have some sort of Standup Meeting each week where everyone talks about what they are doing for the week.  This could avoid multiple people working on the same thing.
* Create 'departments'.  Have different teams that work in different departments (art, sounds, functionality, etc.) and switch departments every sprint.
* Have a person in charge of each sprint.  This person will assign the cards and manage what the class does for each sprint.

## Tips To Be A Good Team Member
* Don't be passive aggressive about your problems with the project.
* Be clear with what you are trying to get across.
* Have a group chat for communication outside of class/school emails

## Tips To Avoid Wasting Work
* Plan out sprints ahead of time, so you don't repeat or replace old work
* Follow standards to avoid redoing items (like image sizes)
* If you're making an asset, be sure to implement the asset as well (ex: If you make a sound, implement the sound too.) Otherwise you are just wasting your time.

## Tips When You Don't Know What To Contribute
* Check Wiki for what we haven't implemented yet

## Code Architecture Tips
* Standardize structures for directories and coding

## Coding Tips
* Create standards for everything before you start the project
* Create format standards for code, or follow already set formatting

## Ways To Avoid Regression

## Git Tips
* Be familiar with GIT before starting the project.  At least understand the basics of how git works.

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
