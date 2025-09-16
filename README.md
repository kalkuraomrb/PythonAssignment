# Git commands to clone develop branch and push changes back.

# Clone repository and checkout develop branch locally
git clone --branch develop <REPO_URL> project-folder
cd project-folder
git status  # confirm you're on develop

# Create a feature branch for your change
git checkout -b feat/add-mapping-function

# Add new files / change files
git add assignment tests README.md

# Commit locally
git commit -m "Add assignment implementation: DB, matching, mapping, tests"

# Push feature branch to remote
git push --set-upstream origin feat/add-mapping-function

# Then open a Pull Request from feat/add-mapping-function -> develop on your git server.
# After review and merge, your changes will be in develop.
