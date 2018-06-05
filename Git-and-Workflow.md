# Git Feature Branch Workflow

## Overview
* The site is hosted from the `master` branch. `master` is **sacred**!
* Default branch is `development`.
* Working **feature branches** will be checked out from local `development`, pushed up to remote when finished and pull requests will be opened to merge with remote `development`.
* Pull requests into `development` will be approved after all tests pass and a team member reviews the changes.
* `Development` will only occasionally be merged into `master` for deployment.
* Please refer to [this](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) workflow guide for more info

## Branch Naming Convention
* Branch names consist of three elements: *Issue Type* `<type>`, *Feature Name* `<name>` and *Issue Number* `#`.

#### `<type>`
```
feature  - New feature.
bug      - Code changes linked to a known issue.
refactor - Updating spaghetti code.
style    - Style updates/changes.
```

#### `<name>`
Always use hyphens `-` to separate words, and keep it short.
* Generally the feature name will depend on a user story.
* Bug/Style/Refactor branches can be named accordingly. 

#### `#`
An issue number must be included for waffle automation.
* Add a pound/hash sign just before the issue number
* Separate the `name` from the issue using a hyphen `-`

#### Examples
```
feature/#12-interactive-map
refactor/#27-add-prop-types
bug/#45-login-ie
style/#99-everything-is-wrong
```
## Git Commits
* **Commit early and often**. It's good for your health. It keeps the bugs at bay.
* Each commit should be a single logical change. Use the [atomic approach](https://www.freshconsulting.com/atomic-commits/) when committing.
* If a commit closes an issue, write within the commit `closes #<issueNumber>`
* Apply these [7 Rules of Commit Messages](https://chris.beams.io/posts/git-commit/)
  * Separate subject from body with a blank line
  * Limit the subject line to 50 characters
  * Capitalize the subject line
  * Do not end the subject line with a period
  * Use the imperative mood in the subject line
  * Wrap the body at 72 characters
  * Use the body to explain what and why vs. how

## Workflow
* **Start new branch**
  * *If you are already coding* but didn't start a new branch or commit
    * `git stash` & `git checkout -b <branch-name>` & `git stash pop` 
  * `git checkout development` - start on local dev branch
  * `git pull` - update local dev from remote dev
  * `git checkout -b <branch-name>` - create new branch + check out
  * `git push -u origin <branch-name>` - push empty branch to remote so Waffle can track it
* **Prepare to pull**
  * `git checkout development` & `git pull` - stay current!
  * `git checkout <branch-name>` - switch back to working branch
  * Don't push buggy code! Run any/all tests now.
  * `git push -u origin <branch-name>` - push branch to remote
  * Go to the repo and open a pull request against `development`
    * Write within the title or description `closes #<issueNumber>`for Waffle automation
  * Have you team review your code, changes and comments and review any suggestions. Always remove `console.logs` and **dead code**. Make sure you are in-line with the style guide.
    * The team member reviewing the request will **rebase and merge** the branch into `development`, not a simple **merge**. This is for a nice and clean `development/master` commit history in the future.
* **After a successful pull request**
  * It's a good idea to remove the branch that was merged to `development` to avoid unused, extraneous branch nonsense.
    * If you need to remove it manually, run `git push --delete origin <branch-name>`. Be sure it is the right branch name!
  * `git checkout development` - move to local dev branch
  * `git pull` - pull recently merged changes
  * `git branch -d <branch-name>` - since branch was successfully merged, delete unused branch
  * `git fetch --prune` - remove local tracking branches that are no longer on remote, more [info](https://stackoverflow.com/questions/20106712/what-are-the-differences-between-git-remote-prune-git-prune-git-fetch-prune)

## TLDR
* One team member reviews all pulls into `development`, all team members review pulls into `master`
* Only pull against the `development` branch from your remote working branch. Once we all agree that the `development` branch is stable and bug free, it will be merged into master for specific and timely deployments.
* When the pull request is accepted, it will be ~merged~ **rebased and merged** into the `development` branch when the pull request:
    * meets the requirements above
    * satisfies the coding standards
    * shows all merge conflicts as resolved
    * is awesome

#### Reference
Above info is sourced from [this](https://coursework.vschool.io/git-commands-and-workflows-cheat-sheet/) great article and past Chingu Voyages! Don't [f up](https://medium.com/@francesco.agnoletto/how-to-not-f-up-your-local-files-with-git-part-1-e0756c88fd3c) git! You've been warned.