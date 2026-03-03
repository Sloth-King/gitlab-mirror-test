How to merge two repo 

# Clone the GitLab repo
git clone https://gitlab.example.com/your-group/your-repo.git myrepo
cd myrepo

# Add GitHub as a remote
git remote add github https://github.com/your-user/your-repo.git

# Fetch both remotes
git fetch origin
git fetch github

# Work on the branch you want to reconcile (example: main)
git checkout -b merge-main origin/main

# Merge the existing GitHub main into this branch, allow unrelated histories if needed
git merge --allow-unrelated-histories github/main -m "Merge existing GitHub history into GitLab main"

# Resolve conflicts if any, then commit
# When ready, push the merged branch to GitHub
git push github merge-main:main

# Repeat for other branches you want mirrored:
# git checkout -b merge-branch origin/branch
# git merge --allow-unrelated-histories github/branch
# git push github merge-branch:branch

# Push tags as well
git fetch github --tags
git push github --tags