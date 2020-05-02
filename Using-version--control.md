## Prerequisites

We are using git for version control you can download it for free [here](https://git-scm.com/downloads).

A git tutorial can be found [here](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners).

## Steps

1. Clone our repository
git clone master

2. Create a new branch
git checkout -b <branch_name>

Branch naming convention:
The branch name will always start with one of the following keywords: issue,bug, branch and a short description of the issue, each word separated by an underscore "_".

Ex Good:
* issue_created_using_version_control_page
* issue_user_login_web_page
* bug_cannot_login_on_android_phones

Ex Bad:
* mybranch123
* task_issue
* this_is_a_branch

3. Solve issue

4. Add changes to local repository
git add <file1Name> <file2Name> ...

5.Commit  changes
git -commit -m"t_<issue_number>: short description of the message"

Each commit message must start with "t_<issue_number>:"
The issue number can be found in the bottom left of a ticket.

![where to find the ticket number](images/ticket_number.PNG)

6. Send changes to server
git push --set-upstream origin <branch_name>

## Example:

1. git clone https://github.com/IAMNOTABARISTA/notabarista.git

2. git checkout -b task_update_readme

3. Implement ticket ...

4. git add Readme.md

5. git commit -m "i_11: update Readme file"
6. git push --set-upstream origin task_create_readme