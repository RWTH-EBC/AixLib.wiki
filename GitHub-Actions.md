In addition to the extensive GitLab-CI integration, the following GitHub Actions are also.

## Slack notification and automated deletion of branches
Since it can unfortunately happen for various reasons that created branches are not merged into the default branch, we have a GitHub action, which marks stale branches and removes them.For this purpose, a scan of all branches in AixLib is performed on the 1st of each month. There are two relevant categories:
1. branches older than 90 days
2. branches older than 180 days 

In the first case, the issue creator is notified that the branch is stale. In the second case, the branch is deleted. However, in order for the branch to be recoverable, a pull request is first created. This allows the branch to be restored at any time (see screenshot). Members of the EBC are additionally informed via Slack about the marking and/or deletion of branches.

![restore_branch 1](https://user-images.githubusercontent.com/27726960/166277352-d54dad62-402a-4480-b629-006560077eae.png)

## Automatic branch creation
In order to keep the naming of branches consistent, a branch is 
 a GitHub action automatically creates a branch based on the issue name when an issue is created.  