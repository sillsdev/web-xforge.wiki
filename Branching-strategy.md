We use trunk-based development. The development branch is `master`. The `sf-qa` and `sf-live` branches generally point to a place on the master branch. The only exception is when a hotfix is created, which will cause them to diverge until the next time we ship, at which point they will be hard reset back to a commit on master.

~We use [Gitflow](http://nvie.com/posts/a-successful-git-branching-model/) with some modifications:~

~- Our `master` branch is the Gitflow `develop` development branch. All pull requests go against `master`.~
~- Our `qa` branch is similar to a Gitflow `release` branch.~
~- Our `live` branch is the the Gitflow `master` production branch.~

~We merge from `master` to the QA testing branch, then ship from the QA branch to the live production branch.~

| Site            | Development Branch | QA Branch | Live Branch |
| --------------- | ------------------ | --------- | ----------- |
| Scripture Forge | `master`           | `sf-qa`   | `sf-live`   |

