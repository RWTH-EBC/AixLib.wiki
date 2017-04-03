**This is still a proposal under construction and should not be actively followed yet**

This page contains information on how to add new models to the library:

- [Think and plan what you want to do](https://github.com/RWTH-EBC/AixLib/wiki/Proposal-for-Git-Workflow#think-and-plan-what-you-want-to-do) 
- [Search for previous work](https://github.com/RWTH-EBC/AixLib/wiki/Proposal-for-Git-Workflow#search-for-previous-work) 
- [Inform your colleagues on what you plan to do](https://github.com/RWTH-EBC/AixLib/wiki/Proposal-for-Git-Workflow#inform-your-colleagues-on-what-you-plan-to-do) 
- [Follow best practices when writing your model](https://github.com/RWTH-EBC/AixLib/wiki/Proposal-for-Git-Workflow#follow-best-practices-when-writing-your-model)
 


##  Adding new models to the library

**Before writing the first line of code**, always start with these 3 steps 
1. think and plan what you want to do (and don't forget *why* you want to do it)
1. search for previous work (you may not need to do it after all)
1. inform your colleagues on what you plan to do (they will be happy to help and learn)

This is a bit of extra work, but we agree with the following part from the [GitLab Handbook](https://about.gitlab.com/handbook/communication/#gitlab-workflow):

>If it is worth spending time on, it is worth creating an issue for it since that enables other people to learn and help.

And it will give you a better foundation to spend your time on the right tasks and create great work.

Once you have gone through this preparation process, you can finally start working on your model.

### Think and plan what you want to do

At least take a minute to answer the following questions for yourself:

- What is your problem?
- Why do you want to solve it?
- How do you want to solve it?
- Who do you think can help you?
- Who do you think will benefit from your solution?

### Search for previous work

It is possible that the model you plan to write already exists, could re-use parts of other models or has at least been dreamed about by someone else. Therefore, build on others' work and take a minute to do some research before writing your own code.

You can start your research here:
- The [AixLib issue tracker](https://github.com/RWTH-EBC/AixLib/issues) documents all of our work. And it has a search bar above the issue descriptions. Use the search to find any previous work on your topic. For this, do not only filter for open issues, but have a look at the closed ones, too.
- It is possible that AixLib contains a model from the [Modelica IBPSA Library](https://github.com/ibpsa/modelica) or from the times before we made good use of the issue tracker. Therefore, also search the library for models that may help you. You can use the search bar on the very top of the [AixLib repository page](https://github.com/RWTH-EBC/AixLib). Also Dymola and OpenModelica have their own search functions. In any case, it is a very good idea to familiarize yourself with AixLib before you start writing your own models. This is not only for models you may directly use, but you also can see some modeling patterns to help you along in other models.
- Just as you should be familiar with AixLib, you should be familiar with the Modelica Standard Library and search there for any models you may be able to re-use.
- In addition, there are many great libraries for modeling building and community energy systems. Especially [Buildings](https://github.com/lbl-srg/modelica-buildings), [IDEAS](https://github.com/open-ideas/IDEAS) and [BuildingSystems](https://github.com/UdK-VPT/BuildingSystems). Make sure to also search these libraries for models and inspiration.

### Inform your colleagues on what you plan to do

Our vision is to use the [AixLib issue tracker](https://github.com/RWTH-EBC/AixLib/issues) as the central platform to communicate about all our work. Therefore, use it to inform everyone about your plans **before you write the first line of code**. Your goal should be to inform everyone who can help you, join the development to learn together and who may re-use your model in the future. Therefore, please do not use 1-line descriptions such as "Add new building model". Instead, try to briefly answer all the questions from the "Think and plan what you want to do"-section for anyone who reads your description. Again, these questions are:

- What is your problem?
- Why do you want to solve it?
- How do you want to solve it?
- Who do you think can help you?
- Who do you think will benefit from your solution?

In addition, it is great if you can quickly summarize the results of your search for previous work.

### Follow best practices when writing your model

At this point, we assume you have thought about what and why you want to model, you know the existing models that can help you, you have informed everyone about your plans, and received their feedback and input.

Now it's time to actually start modeling. During this process, please keep the following things in mind:

- Make sure to follow our [Modelica Guidelines](https://github.com/RWTH-EBC/AixLib/wiki/Modelica-guidelines), especially the [naming conventions for your variables](https://github.com/RWTH-EBC/AixLib/wiki/Namespaces)
- Please document every model according to our [Documentation guidelines](https://github.com/RWTH-EBC/AixLib/wiki/Documentation)
- Whenever possible, do provide an example model to demonstrate that your new development works as intended. The documentation of the example should include all the information any other person would need to check if the model runs correctly (i.e. What are you trying to show? How should the model behave? What result variables are interesting?...).
- Regarding your Git workflow: Commit often, write good commit messages, and make the smallest pull requests possible. If you develop a large package, it is much appreciated to make multiple pull requests along the way. The faster we can review a pull request, the better.



## Inspiration from the GitLab Handbook

*This is largely copied from the [GitLab Handbook](https://about.gitlab.com/handbook/communication/#gitlab-workflow)*

1. Always create an issue for things you work on. If it is worth spending time on, it is worth creating an issue for it since that enables other people to learn and help. You can always edit the description or close it when the problem is something different or disappears.
1. If two issues are related, crosslink them (a link from each issue to the other one). Put the link at the top of each issue's description with a short mention of the relationship (Report, etc.). If there are more than 2 issues, use one issue as the central one and crosslink all issues to this one. 
1. After a discussion about a feature update the issue body (The very first post describing the issue) with the consensus or final conclusions. This makes it much easier to see the current state of an issue for everyone involved in the implementation and prevents confusion and discussion later on.
1. Submit the smallest item of work that makes sense. When creating an issue describe the smallest fix possible, put suggestions for enhancements in separate issues and link them. If you're new to AixLib and are writing documentation or instructions, submit your first merge request for at most 50 lines.
1. Do not leave issues open for a long time, issues should be actionable and realistic. If you are assigned to an issue but don't have time to work on it, assign it to someone else. *If nobody is assigned to an issue and it is not a priority, please ensure the community can help and close it.* (**For discussion**)
1. We try not to assign issues to people but to have people pick issues in a milestone themselves.
1. Assign an issue to yourself as soon as you start to work on it, but not before that time. If you complete part of an issue and need someone else to take the next step, re-assign the issue to that person.
1. When re-assigning an issue, make sure that the issue body contains the latest information. The issue body should be the single source of truth.
1. When working on an issue, ask for feedback from your peers. For example, if you're a designer and you propose a design, ping a fellow designer to review your work. If they approve, you can move it to the next step. If they suggest changes, you get the opportunity to improve your design. This promotes collaboration and advances everyone's skills.
1. Even when something is not done, share it internally so people can comment early and prevent rework. Mark the merge request Work In Progress so it is not merged by accident.
1. When you create a merge request, mention the issue(s) that it solves in the description. If any followup actions are required on the issue after the merge request is merged, like reporting back to anyone or writing documentation, avoid auto closing it by saying Fixes #1 or Closes #1. Otherwise use auto-closing.
1. Once a merge request is created, make sure to assign it to the proper person.
1. Once a merge request has gone through review by a reviewer, they will assign it to a maintainer who will do a final review and perform the actual merge if satisfied.
1. When you are done with your merge request, remove the WIP prefix and assign the merge request to someone to review and merge it. You can still make changes based on feedback of course, but by removing the WIP prefix it clarifies that the main body of work has been completed.
1. When a merge request is done, set its milestone to the version it should be included in.
1. If you are assigned to review and merge a merge request and would like the creator to make some changes, comment on the merge request and assign it back to the creator. When they have addressed the concern, they will re-assign it to the reviewer.
1. If you are assigned to merge a merge request and there is a merge conflict, consider trying to resolve it yourself instead of asking the merge request creator to resolve the conflict. If it is easy to resolve you avoid a round trip between you and the creator, and the merge request gets merged sooner. This is a suggestion, not an obligation.
1. If you ask a question to a specific person, always start the comment by mentioning them; this will ensure they see it if their notification level is mentioned and other people will understand they don't have to respond.
1. Do not close an issue until it is fully done, which means code has been merged, all issue trackers are updated and any documentation is written and merged.
1. When closing an issue leave a comment explaining why you are closing the issue.
1. If a user suggests an enhancement, try and find an existing issue that addresses their concern, or create a new one. Ask if they'd like to elaborate on their idea in one of these issues.
    
## Student Work

*Do we need a separate guideline for students?*