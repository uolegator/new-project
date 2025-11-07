#!/bin/bash
# Create new repository locally and initiate it with the first commit
mkdir new-project
cd new-project
git init
echo "TODO:add readme contents" > README.md
git add README.md
git commit -m "init"

# Create repository on GitHub and push to it
gh auth login
gh repo create "new-project" --public --source "." --remote "origin" --description "DevOps course week 2"
git push -u origin main

# Prepare README as changes in a development branch
git checkout -b development
cat "../devops_week2_setup_repo.sh" > README.md   # Note: this is my way, please feel free to modify README the way you want
git add README.md
git commit -m "PROM-42164 #comment Added step-by-step instructions to README #in-progress"
git push origin development

# Merge branches
git checkout main
git merge development
git status
git push origin main
