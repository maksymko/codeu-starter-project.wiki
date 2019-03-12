This is the recommended workflow for working on a feature, fixing issue etc. Basically, if you want to create a Pull Request for something, this is where you should start.

If you have a lot of experience working with Git and Github, you can use whatever is comfortable for you. If not, doing things this way should prevent many headaches.

## Start Clean

We will create a new branch from `master` for every new feature or issue we want to create pull request for. First, we need to sync our local master with the remote master.

```
git checkout master
git fetch
git rebase origin/master
```

Now we have pulled all the changes from the remote master into our local master.

## Create New Branch

For each feature, we will create a new branch. After we are done with this feature, i.e. we have created Pull Request and the Pull Request has been merged into the origin's master, the branch will be deleted. Since we are working on some awesome feature, we'll call our branch `awesome_feature`. If you set the variable `$BRANCH_NAME` to the name of your branch, all other commands should be copy-pastable.

```
BRANCH_NAME=awesome_feature
git checkout -b ${BRANCH_NAME}
```

It is important that **you are the only person working on this branch**, for this process to work.

## Hack

Make some changes, add files, create new commits. This is something that you already know how to do, so I'm not going to give examples here.

## Push Your Branch

This will create a branch with the same name in the `origin`.

```
git push --set-upstream origin ${BRANCH_NAME}
```

## Create Pull Request

There is also a [separate doc](Create-a-Pull-Request) for this, which should have this covered.

## Make Requested Changes

Let's say your reviewer requested some changes. Simply create new commits on `${BRANCH_NAME}` and *push your branch to the origin*.

... hack ... hack...

```
git add .
git commit
git push
```
**NOTE**: In the near future, there will be an extra step here of fixing up your commits.

## Submit Your Pull Request

After your Pull Request is approved, submit it. You already know how to do this.

## Clean Up

Once the changes are submitted, delete the branch in the origin. Just go to [branches](/maksymko/codeu-starter-project/branches), find your branch and click the trash icon.

Now that your master has fallen behind origin master, you need to rebase it again. This step is the same as [the first step](#start-clean) in this process.

Delete your local branch:

```
git branch -d ${BRANCH_NAME}
```
