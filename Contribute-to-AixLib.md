Thanks for contributing to the **AixLib**, the following pages describe tasks and responsibilites by changing code. We encourage you to follow this workflow, which is inspired by [Annex60],[BuildingSystem] and [IDEAS].

If you are a member of [RWTH-EBC](https://github.com/RWTH-EBC) you can directly write to the repository. If you are not member you need to create a [fork](https://help.github.com/articles/fork-a-repo/) of **AixLib**.

## Bugfixes
1. Open a new issue in the [Issues section](https://github.com/RWTH-EBC/AixLib/issues/new), assign it to the one who can address it (which may be you) and apply the _bug_ lable. The issue has to has a clear title (e.g. Bug in Class Y).
2. Create a new branch starting from the **master**, call this branch according to the created issue _'issue##\_BugClassY_'
3. Document your changes in rather small steps/commits. Try to use choose short commit messages (maximum 140 characters). You may want to include in the commit message a string such as #17. This will automatically add a link to the commit from the issue. 
4. Watch the evolution of the **master** if it changes, merge the latest version into your branch.
5. Increase the version number in [README](https://github.com/RWTH-EBC/AixLib/blob/master/README.md) and [package.mo of **AixLib**](https://github.com/RWTH-EBC/AixLib/blob/master/AixLib/package.mo) in a **single **commit.
5. Create a pull request with **master** as _base_ and your branch as _compare_. And assign the pull request to someone for reviewing and merging it into the master.
6. When reviewing other's code, add your comments on the issue tracker. If the revisions need further work, assign these to the original author.
7.  the revisions are reviewed and correct, accept the pull requests, delete the branch, close the issue and publish a new release.


## New release

## New/improve feature
