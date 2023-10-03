Welcome to my Git wiki!

### 1. Undo your commit but leave your files.
Scenarios: Your last commit has sensitive data like password, secret and connection strings.

`git reset --soft HEAD~1`

### 2. Git rebase

rebase your current branch (merge latest code from master into your branch)
`git rebase master`

### 3. Modify the last commit message

Assume you have this message in your last commit:

`git commit -m "Add Redis to ABCD service"1`

You can use -amend to modify the message:

`git commit --amend -m "Add Redis to AB service"`