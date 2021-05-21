Welcome to the Bulldog Books wiki!

# Getting Started

Clone the project with: `git clone https://github.com/galaxyproduction/bulldog-books.git`

Once you clone the project, type `git push --set-upstream origin develop`. This will guarantee that you push to the development branch with `git push`.

To install all the dependencies run `npm install`

# Adding features

We are using the [gitflow branching model](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). This means that we create new branches off of develop to implement and test new features. Once the feature is done, we then merge that branch back into develop. Our master branch will be used for all our "production" deliverables.

To do this create a new branch on develop with `git branch name-of-branch`, then checkout that branch with `git checkout name-of-branch`. Here you can commit you changes like normal. Once you are done, checkout develop, and merge the branches together: `git merge name-of-branch`.

# Automatically closing issues

You can automatically close an issue if you refer to the issue's id in the commit message.\
Some examples:
- fixes #--
- fixed #--
- closes #--
- closed #--
- resolves #--
- resolved #--

# Adding to the wiki

If you want to update your local wiki, cd into the bulldog-books-wiki folder and run: `git pull`

## Adding to the wiki from Github
You can click on edit page, and write the markdown straight from github. 

## Adding to the wiki from your local machine
If you want to edit the wiki on your local machine, cd into the bulldog-books-wiki folder, and make the changes you want.

Create a commit like normal on the master branch, the push the changes up: `git push`.

Finally, cd back into the bulldog-books main folder, create another commit, and push it up. 
- The wiki is added as a submodule into our repo, so that is why we have to create two commits.