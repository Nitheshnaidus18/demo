Git Lab Record

Experiment 01: Setting Up & Basic Commands

Step 1: Create a new directory


mkdir prathik

Step 2: Move into the directory


cd prathik

Step 3: Initialise a GIT repository


git init

Step 4: Create a new file


echo sentence > sample.txt

Step 5: Check the repository status


git status

Step 6: Add the file to the stagging area


git add sample.txt
# or
git add .

Step 7: Commit the changes


git commit -m "Any message"

Step 8: To view the commit history


git log

Experiment 02: Creating and Managing Branches

Part A

Step 1: Open git bash


Create a new folder in git bash


mkdir experiment2

Step 2: Go into the directory


cd experiment2

Step 3: Initialize a GIT repository


git init

Step 4: Create a new file


echo sentence > sample.txt

Step 5: Add the file to the stagging area


git add sample.txt

Step 6: Commit the changes


git commit -m "Saved successfully"

Part B

Step 2: Check the current branch


git branch

Step 3: Create a new branch named Feature branch


git branch feature-branch

Step 4: Switch to the feature-branch


git checkout feature-branch
# or
git switch feature-branch

Step 5: Make a changes in the branch create or edit


echo "This is a feature branch" > feature.txt

Step 6: To add feature branch


git add feature.txt

Step 7: To commit


git commit -m "initial commit"

Step 8: Switch back to master branch


git switch master
# or
git checkout master

Step 9: Merge feature branch to Master


git merge feature-branch

Step 10: Verify the Merge


git log --oneline

Experiment 03: Creating and Merging Branches

Step 1: Make changes to existing file


echo "CSE Branch" > file3.txt

Step 2: Check the GIT Status


git status

Step 3: Stash the changes


git stash

Step 4: Switch to another branch


git switch feature-branch
# or
git checkout feature-branch

Step 5: Verify the Stash list


git stash list

Step 6: Switching back to main branch


git checkout master

Step 7: Apply the stashed changes


git stash apply

Step 8: Verify the changes


git status

Experiment 04: Collabration and Remote Repositories

Step 1: Create new directory


mkdir exp4

Step 2: Move into the directory


cd exp4

Step 3: Clone the repository


git clone repository URL (copy from github)

Step 4: Enter the clone repository


cd Experiment4 (repository name)

Step 5: Verify the repository & check the files


ls

Step 6: Verify the remote repository


git remote -v

Experiment 05: Collabration and Remote Repository

Step 1: Create a Remote Repository and Copy the URL


Step 2: Open GitBash Create directory and change directory


mkdir experiment5
cd experiment5

Step 3: Add the origin repository using remote


git remote add origin URL

Step 4: Check remote


git remote -v

Step 5: Set the URL of the Copied repository


git remote set-URL Origin github repository URL

Step 6: Set the latest changes


git fetch origin

Step 7: Rebase your local branch


git rebase origin/main

Step 8: To commit


git commit -m "Initial Commit"

Step 9: Verify status


git status

Experiment 06: Collaboration and Remote Repositories

Step 1: Switch to feature-branch


git checkout feature-branch

Step 2: Modify an existing file (for example, file1.txt)


echo "New line for Experiment 6" >> file1.txt

Step 3: Add the changes


git add file1.txt

Step 4: Commit the changes


git commit -m "Updated file1.txt"

Step 5: Switch to main


git checkout main

Step 6: Merge with a custom message


git merge --no-ff feature-branch -m "Merged feature-branch into main"

Step 7: Verify


git log -oneline

Experiment 07: Git Tags and Releases

Step 1: Login Into your GitHub account in the browser


Step 2: Create or enter a directory and initialize the repository


mkdir exp7
cd exp7
git init

Step 3: Create a file app.txt, add the file and commit the changes


echo "Version 1.0" > app.txt
git add .
git commit -m "Release Version 1.0"

Step 4: Verify and tag the file with alias name by using commit ID


git log --oneline
git tag v1.0 <Commit Id>

Step 5: Add the origin repository using remote and set the repository


git remote add origin (Copied URL)
git remote set-url origin (copied URL)

Step 6: Push Version Tag to Remote and Verify Tag Details


git push origin v1.0
git show v1.0

Experiment 08: Advanced Git Operations

Step 1: Initialize a repository by creating a new directory and enter into the directory


mkdir exp8 && cd exp8
git init

Step 2: Create a text file in the master branch and save it


echo "Main" > main.txt && git add . && git commit -m "Initial Commit"

Step 3: Create a new branch named "source-Branch" and Switch


git checkout --b source-branch

Step 4: Create a 3 text files in the source-branch branch and save it


echo "First Commit" > a.txt && git add . && git commit -m "This is the first commit A"
echo "Second Commit" > b.txt && git add . && git commit -m "This is the second commit B"
echo "Third Commit" > c.txt && git add . && git commit -m "This is the third commit C"

Step 5: Get the log history


git log --oneline

Step 6: Switch branch to master


git checkout master

Step 7: Create a text file in the master branch and save it


echo "This is a readme file" > readme.txt && git add . && git commit -m "Add this file in master"

Step 8: Merge the files from source-branch to master branch without merging the whole branch


git cherry-pick <first commit>^..<last commit>

Step 9: Get the log history of all in a single line and list of file present


git log --oneline --graph --all
ls

Experiment 09: Analysing and Changing Git History

Step 1: Initialize a repository by creating a new directory and enter into the directory


mkdir exp9 && cd exp9 && git init

Step 2: Create two text files in the master branch and save it


echo "Hello" > hello.txt && git add . && git commit -m "Initial Commit"
echo "World" >> hello.txt && git add . && git commit -m "Initial Commit"

Step 3: Get the log history


git log --oneline --graph --all

Step 4: Show the details of a specific commit


git show <commit ID>

Experiment 10: Analysing and Changing Git History

Step 1: Initialize a repository by creating a new directory and enter into the directory


mkdir exp10 && cd exp10 && git init

Step 2: Create a function "mc()" to make commits with a given date and author


mc(){
    echo "$3" >> f.txt
    git add f.txt
    GIT_COMPUTER_DATE="$1" git commit --date="$1" --author="$2" -m "$3"
}

Step 3: Create a variable "J" containing the author's name and Email address


J="JhonDoe <jhon@gmail.com>"

Step 4: Create a sample commits between the range


mc "2024-11-20T10:00:00" "$J" "Old commit from 2024"
mc "2025-02-15T11:30:00" "$J" "Add login page"
mc "2025-06-10T14:00:00" "Alice <alice@gmail.com>" "Update README"
mc "2025-09-05T09:45:00" "$J" "Fix login bug"
mc "2026-01-10T16:00:00" "$J" "Commit from 2026"

Step 5: Display all commits by a specific author


git log --author -- "john@gmail.com" --oneline

Step 6: Display commits by author within a date range


git log --author="jhon@gmail.com" --since="2025-01-01" --until="2025-12-31 23:59:59" --oneline

Experiment 11: Analysing and Changing Git History

Step 1: Initialize a repository by creating a new directory and enter into the directory


mkdir exp11 && cd exp11 && git init

Step 2: Use a for loop to create seven commits in f.txt


for i in 1 2 3 4 5 6 7; do
    echo "lines $i" >> f.txt
    git add f.txt
    git commit -m "Commit Number $i"
done

Step 3: Display the latest five commits in a single line


git log -5 --oneline

Experiment 12: Analysing and Changing Git History

Step 1: Initialize a repository by creating a new directory and enter into the directory


mkdir exp12 && cd exp12 && git init

Step 2: Create and Commit a file named "notes.txt"


echo "Line 1" > notes.txt && git add . && git commit -m "Initial Commit"

Step 3: Add, Stage and Commit the incorrect changes


echo "Line 2 - Wrong Change" > notes.txt && git add . && git commit -m "Add Wrong Line"

Step 4: Display the contents of the file


cat notes.txt

Step 5: Get the History of Commit


git log --oneline

Step 6: Revert the incorrect changes


git revert --no-edit <Commit ID>

Step 7: Verify the contents in the file


cat notes.txt

Step 8: Verify the updated commit history


git log --oneline
