
The first task on a job is to create a feature branch. Branch off of the **master** branch.

```bash
git checkout master
git pull
git checkout -b feature/<featureName>
```

Do some useful work and commit it.

Upload your work:

```bash
git push origin feature/<featureName>
```

Rebase often (at least at the start of the day, and before making a PR). Force pushing to your own branch is fine (even during review).

Make PR's against the **master** branch. If the **master** branch has moved on since the feature branch was made, rebase your changes on top of the **master** branch before making your PR.

Ensure all [tests](#testing) are passing before submitting a PR.

We use [Reviewable](https://reviewable.io/) for GitHub Pull Requests (PRs). When submitting a PR, a **This change is Reviewable** link is added to the PR description. Remember to click the **Publish** button after adding comments in Reviewable.

If the person reviewing feels comfortable to approve it they can. However if they want other eyes on it, mention it in a comment on the PR.
If you have minor changes to request on a PR you can say 'Make change X and then LGTM'. This means the person making the PR can merge it themselves after the requested change.
People merging PRs can and should rebase the completed PR change (default to squash and rebase unless commits have good reason to stay separate).

Delete the PR branch after merge.


