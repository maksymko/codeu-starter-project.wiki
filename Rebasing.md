There is a pretty good (and colorful) tutorial on what exactly is [rebase and merge](https://tobywf.com/2018/01/the-ultimate-git-merge-vs-rebase-tutorial/).

While it is important to understand the concepts, you don't have to try to read the entire doc right now. The idea here is to give you a quick recipes that you can use for most common scenarios.

## Integrating Changes

Suppose you are working on your branch `my_awesome_feature`. While you were doing that somebody submitted a new Pull Request into the master and you need to integrate those changes into your branch:

```
YOUR_BRANCH=my_awesome_feature
# This assumes that the origin is set to git://github.com/maksymko/codeu-starter-project, which is probably the case
# for most of you.
git fetch
# What we just did is we have *downloaded* new changes from the repo to our local computer.
# Next, let's integrate the changes from the upstream master into our local master
git rebase master origin/master
# Next, let's bring integrate the changes from the master into your own branch.
git rebase $YOUR_BRANCH master
```

If the rebase fails, it may ask you to resolve conflicts manually. This is very similar to what you would do with merge. However, this is unlikely to happen in a scenario where you have only one developer working on one branch.