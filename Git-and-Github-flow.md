The goal of a dev git flow is to have a common naming convention and process in order to improve management of PR and ci/cd, but also to have a better git history overview

### 1. Checkout/Pull dev branch

Before to start a new dev , you first need to get the last "dev" branch up to date

```sh
git checkout dev
git pull
```

### 2. Create a new working branch

In order to help CI pipeline and to have a common naming convention branch name we must be `<ISSUE_TYPE>-<ISSUE_ID>-<SHORT_DESC>` with:

- **ISSUE_TYPE** = epic | bug | release | feat (for improvement or new feature)

- **ISSUE_ID** = Github issue id (if no id , please set your **username**)

- **SHORT_DESC** = whatever text you want (no space or / or\). This could be in camelCase or StartCase or snake_case or kebab-case or ...

```sh
git checkout -b bug-66666-this_bug_makes_me_crazy

OR

git checkout -b ../feature-39042-MyWondefulFeature -b feature-39042-MyWondefulFeature
```

### 3. Code and Commit changes

Use a single line commit message with the naming convention: `<COMPONENT>: Closes #<ISSUE_ID> <ISSUE_TITLE>` with

- **COMPONENT** = The component name (server , admin, mobile, ...).

- **ISSUE_ID** = The github issue ID with the # character ( #12345 )

- **ISSUE_TITLE** = A short description. Can be the same than the issue to help matching both

```sh
git commit -a -m "mobile: Closes #12345 This is my short description"
```

> Notes
>
> - In case of several commits in the same branch , only the first one should be well named to be used on PR creation
> - A development can have several commits in the branch but note that all commits will be squashed into one in the PR (see below)

### 4. Push the branch into origin

```sh
git push --set-upstream origin bug-66666-this_bug_makes_me_crazy
OR
git push #if you set the following config: git config --global push.default current
```

### 5. Create a PR and request a review to 1 (or 2 reviewers)

PR base branch must be `dev`

PR should have the commit message convention: `COMPONENT: Closes #<ISSUE_ID> <ISSUE_TITLE>` ([as your first commit message]

### 6. The Reviewer reviews and squashes

- Check the PR destination (base branch=dev)
- Review code then approve it or request changes ( in this case go to #3)
- Last approver squash the PR and before the squash confirmation, review the final commit message (see commit message convention)
- Delete the branch as proposed on PR after squash

> Notes: Thanks to "Closes #XXXXX" keywords the PR completion will automatically close the associated issue so you should not close the issue by yourself

## 7. Ensure that local and remote branches are delete

- Remove the local branch

```sh
git branch -D <BRANCH_NAME>
```

- Eventually clean outdated remote branches

```sh
git fetch --all --prune
```
