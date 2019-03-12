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

For each feature, we will create a new branch. After we are done with this feature, i.e. we have created Pull Request and the Pull Request has been merged into the origin's master, the branch will be deleted. Since we are working on some awesome feature, we'll call our branch `awesome_feature`:

```
git checkout -b awesome_feature
```

It is important that **you are the only person working on this branch**, for this process to work.

## Hack

Make some changes, add files, create new commits. This is something that you already know how to do, so I'm not going to give examples here.

## Create Pull Request

There is also a [separate doc](Create-a-Pull-Request) for this, which should have this covered.
