Welcome to the GitWikis wiki!
1. Undo your commit but leave your files.
Scenarios: Your last commit has sensitive data like password, secret and connection strings.

**git reset --soft HEAD~1**

2. Modify the last commit message
last commit message:
git commit -m "Add Redis to ABCD service"

Modify the last message:
git commit --amend -m "Add Redis to AB service"