The following two branches must exist in any repository that is integrated into Emora:

* `master`: this branch includes stable codes only.
* `dev`: this branch includes codes under development.

The followings show steps you should follow when you develop:

1. Create a new branch from the `dev` branch. The branch name should be your Github ID.
1. Merge your branch to `dev` periodically (preferably daily). If you wait too long to merge, you may encounter lots of conflicts.  You are **responsible** for resolving any conflict caused by your merge.  Members who frequently cause conflicts without getting them resolved will not be appreciated.
1. Once you merge your branch to `dev`, delete the branch.
1. Repeated 1-3 for further development.

It is **very important** to follow these policies; otherwise, we will not be able to work as a team.
Please remember `git` is designed for collaboration, not for backing up your own code.