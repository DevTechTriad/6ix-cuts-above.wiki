Welcome to the 6ix-cuts-above wiki!

Below are the instructions for creating your own feature branch and pushing:

* Within your github repo, type `git checkout -b feature-<"DESCRIPTION">`
* `git branch` to check which branch you are in 
* Complete development
* `git commit -am <"COMMIT_MESSAGE">` OR `git add . && git commit -m <"COMMIT_MESSAGE">`
* `git push --set-upstream origin feature-<"DESCRIPTION">`

Someone else will review the pull request and approve it. Once approved, the main developer will go back and merge their pull request. 

Once merged, DELETE FEATURE BRANCH on GitHub and also on your local workstation by typing the following command:

```sh
git branch # Check branch
git checkout main # Switch to main branch
git branch -d feature-DESCRIPTION # Delete feature branch
git branch # Check branch
```